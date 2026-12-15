---
title: "Camel Routes as LangChain4j Guardrails in Camel 4.25"
date: 2027-01-15 # TBD: set to the Camel 4.25.0 release date
draft: true
authors: [jiriondrusek]
categories: ["AI", "Camel"]
preview: "Camel 4.25 adds the ai-guardrail component: a Camel route checks the prompt or answer of a LangChain4j agent or AI service, and passes, rewrites or rejects it."
keywords: ["apache camel", "ai guardrail", "langchain4j", "llm", "camel quarkus"]
---

<!-- RELEASE CHECKLIST (draft; delete this and all other HTML comments before draft: false, as unsafe = true renders them into the page):
1. Date: set to the Camel 4.25.0 release date (drop "# TBD" on line 3); move the folder to blog/<YYYY>/<MM>/ if the month changes.
2. Kamelet: is ai-guardrail-source (camel-kamelets PR 3416) merged and released in camel-kamelets 4.25.0?
   Yes: use the "ships" sentence in the Kamelet section and link /camel-kamelets/next/ai-guardrail-source.html.
   No: delete the Kamelet section and end the intro with "This post covers the component, the `langchain4j-agent` integration and Camel Quarkus."
3. Camel Quarkus: confirm the extension ships in Camel Quarkus 4.1.0 on Camel 4.25 (Camel Quarkus section and "Use It in Your Project").
4. CQ link: /camel-quarkus/next/... is built from CQ main; publish only after camel-main is merged to CQ main (the page exists only on camel-main today).
5. Retry/reprompt with @CamelGuardrails: see the TODO in the Camel Quarkus section.
-->

Camel 4.25 makes a Camel route a guardrail for an AI agent. The new `camel-ai-guardrail` component checks the user text before it reaches the model, or the answer of the model before it reaches the user. The routes run as LangChain4j `InputGuardrail` and `OutputGuardrail`, and you attach them by tag, like [AI Tool](/components/next/ai-tool-component.html) routes.

This post covers the component, the `langchain4j-agent` integration, Camel Quarkus and a new Kamelet.

## The Problem: Guardrails Are Code

LangChain4j guardrails are Java classes, compiled into the agent. That is fine for a regex. It is less fine when the policy changes more often than the agent, is shared by several agents, or needs things Camel already does well:

- **Calling out.** Ask a moderation service, a PII detector or a policy engine over HTTP.
- **Declaring it.** A route can live in YAML next to the rest of the integration.
- **Seeing what happens.** A guardrail route fires events and has JMX counters.

## The Solution: `ai-guardrail`

The [`ai-guardrail`](/components/next/ai-guardrail-component.html) component is a consumer. A route that starts from it gets the text to check as the body and returns its verdict in the `CamelAiGuardrailOutcome` header:

```
┌─────────────────────┐    ┌─────────┐    ┌─────────────────────┐
│ ai-guardrail:       │    │         │    │ ai-guardrail:       │
│ type=input          │───▶│  model  │───▶│ type=output         │
│ tags=support        │    │         │    │ tags=support        │
└─────────────────────┘    └─────────┘    └─────────────────────┘
  check the prompt                          check the answer
```

| Outcome | Result |
|---|---|
| `success` | the text passes unchanged |
| `rewrite` | the body replaces the text |
| `failure` | the text is rejected with `CamelAiGuardrailMessage`; the next guardrails still run |
| `fatal` | the text is rejected, and no other guardrail runs |
| `retry` | `output` only: the answer is rejected and the model is called again |
| `reprompt` | `output` only: as `retry`, and `CamelAiGuardrailReprompt` is sent to the model as a new user message |

The outcomes and chain rules are those of LangChain4j. The routes of a tag run by ascending `order`, then by name. A `rewrite` passes the new text to the next guardrail.

The context comes as exchange properties: `CamelAiGuardrailType`, `CamelAiGuardrailName`, `CamelAiGuardrailMemoryId`, `CamelAiGuardrailUserMessage` (`output` only, not for Quarkus `@CamelGuardrails` services) and `CamelAiGuardrailInvocationParameters`.

### Fail Closed

A guardrail that breaks must not let the text through. So the text is rejected as `fatal` when:

- the route sets no outcome (unless `implicitSuccess=true`), a blank or unknown one, `retry`/`reprompt` on an `input` route, `reprompt` without a text, or `rewrite` without a body;
- the route throws, or takes longer than `timeout` (30 seconds by default);
- the error handler handled an exception (`onException` with `handled(true)`, dead letter channel), whatever the outcome;
- the route is saturated, stopped, suspended or not started yet;
- a tag of the call has no route of the type of the call.

The fatal message names the guardrail, never the exception text, and the component never logs the checked text. The LangChain4j adapters log the cause of a fatal at `DEBUG`, which may quote the text: keep `DEBUG` off for `org.apache.camel.component.langchain4j.core.guardrails`.

## A Plain Camel Example

The `guardrailTags` option of the [`langchain4j-agent`](/components/next/langchain4j-agent-component.html) component attaches the routes of its tags to the agent. Reject a prompt with a US social security number:

<!-- source: camel components/camel-ai/camel-langchain4j-agent/src/main/docs/langchain4j-agent-component.adoc ("Java DSL: reject a prompt with a US social security number"); same routes tested in LangChain4jAgentRouteGuardrailsStringOptionTest.java -->
```java
from("direct:support")
    .to("langchain4j-agent:support?agentConfiguration=#supportAgentConfig&guardrailTags=support");

from("ai-guardrail:no-ssn?type=input&tags=support")
    .choice()
        .when(body().regex("(?s).*\\b\\d{3}-\\d{2}-\\d{4}\\b.*"))
            .setHeader("CamelAiGuardrailOutcome", constant("failure"))
            .setHeader("CamelAiGuardrailMessage", constant("SSN is not allowed"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

`supportAgentConfig` is an `AgentConfiguration` bean with the chat model. A rejected prompt never reaches the model: the call fails with a LangChain4j `InputGuardrailException` whose message carries `CamelAiGuardrailMessage`.

The same in the YAML DSL:

<!-- source: camel components/camel-ai/camel-langchain4j-agent/src/main/docs/langchain4j-agent-component.adoc ("YAML DSL: the same agent and guardrail route") -->
```yaml
- route:
    from:
      uri: direct:support
      steps:
        - to:
            uri: langchain4j-agent:support
            parameters:
              agentConfiguration: "#supportAgentConfig"
              guardrailTags: support
- route:
    from:
      uri: ai-guardrail:no-ssn
      parameters:
        type: input
        tags: support
      steps:
        - choice:
            when:
              - simple: "${body} regex '(?s).*\\b\\d{3}-\\d{2}-\\d{4}\\b.*'"
                steps:
                  - setHeader:
                      name: CamelAiGuardrailOutcome
                      constant: failure
                  - setHeader:
                      name: CamelAiGuardrailMessage
                      constant: SSN is not allowed
            otherwise:
              steps:
                - setHeader:
                    name: CamelAiGuardrailOutcome
                    constant: success
```

The agent checks the prompt with the tags that have an `input` route and the answer with the tags that have an `output` route. A tag with no route at all fails the startup of the agent route, so an agent is never silently unguarded; an agent route added later fails its calls instead. The guardrail routes may come after the agent route.

The route guardrails run before the guardrail classes of the `AgentConfiguration`, which get the rewritten text.

### Retry and Reprompt

An `output` route can ask for a better answer. `reprompt` sends a hint to the model:

<!-- source: camel components/camel-ai/camel-ai-guardrail/src/main/docs/ai-guardrail-component.adoc ("Retry and reprompt"); the outcomes are tested in camel-langchain4j-agent LangChain4jAgentRouteGuardrailsRetryTest.java -->
```java
from("ai-guardrail:concise?type=output&tags=support")
    .choice()
        .when(body().regex("(?s).{501,}"))
            .setHeader("CamelAiGuardrailOutcome", constant("reprompt"))
            .setHeader("CamelAiGuardrailMessage", constant("Answer too long"))
            .setHeader("CamelAiGuardrailReprompt", constant("Answer in at most three sentences"))
        .otherwise()
            .setHeader("CamelAiGuardrailOutcome", constant("success"))
    .end();
```

`guardrailMaxRetries` sets how many times the answer is checked, the first one included: `3` allows two retries, `0` or `1` disables them.

<!-- source: camel components/camel-ai/camel-langchain4j-agent/src/main/docs/langchain4j-agent-component.adoc (guardrailMaxRetries YAML); option tested in LangChain4jAgentRouteGuardrailsRetryTest.java -->
```yaml
- route:
    from:
      uri: direct:support
      steps:
        - to:
            uri: langchain4j-agent:support
            parameters:
              agentConfiguration: "#supportAgentConfig"
              guardrailTags: support
              guardrailMaxRetries: 3
```

Without it, an `aiServicesCustomizer` value applies, else the LangChain4j default (`2`, one retry), or `quarkus.langchain4j.guardrails.max-retries` on Quarkus (default `3`). The rules follow LangChain4j:

- A `retry` or `reprompt` stops the chain, and the next answer is checked by all guardrails again.
- After a `rewrite` earlier in the chain, a `retry` or `reprompt` is fatal. When an earlier route did the rewrite, it is also counted and reported as `fatal`, with the reason `RETRY` or `REPROMPT`.
- When the attempts run out, the call fails with an `OutputGuardrailException`. The last `retry` or `reprompt` is still counted as such: watch the exception to see exhausted calls.

Each attempt runs the routes again, so keep them idempotent. The reprompt text goes to the model: no secrets in it.

### Without the Agent Component

Any LangChain4j AI service can run the routes. Add `camel-ai-guardrail` next to `camel-langchain4j-core`:

<!-- source: camel components/camel-ai/camel-ai-guardrail/src/main/docs/ai-guardrail-component.adoc ("Using the guardrails with LangChain4j"); same API in camel-langchain4j-core CamelRouteGuardrailRetryTest.java -->
```java
Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(chatModel)
        .inputGuardrails(new CamelRouteInputGuardrail(camelContext, List.of("support")))
        .outputGuardrails(new CamelRouteOutputGuardrail(camelContext, List.of("support")))
        .build();
```

### Monitoring

A `failure`, `fatal`, `retry` or `reprompt` fires an `AiGuardrailEvent` with the guardrail name, tags, type, outcome and a reason (`NO_OUTCOME`, `TIMEOUT`, `NO_ROUTE`, ...). It never carries the checked text. Each guardrail consumer counts its calls (`CallCount`, `FailureCount`, `RetryCount`, ...), exposed over JMX with `camel-management`.

## Camel Quarkus

<!-- TODO release: confirm the Camel Quarkus version (4.1.0, on Camel 4.25). -->
The preview `camel-quarkus-ai-guardrail` extension is new in Camel Quarkus 4.1.0, which uses Camel 4.25. The `guardrailTags` option of `langchain4j-agent` works as above, in JVM and native mode.

With Quarkus LangChain4j (add `quarkus-langchain4j-core` and a model provider), `@CamelGuardrails("<tag>")` selects the routes of a `@RegisterAiService` interface. `CamelInputGuardrail` and `CamelOutputGuardrail` run the `input` and `output` routes of that tag:

<!-- source: camel-quarkus camel-main integration-tests/ai-guardrail/src/main/java/org/apache/camel/quarkus/component/ai/guardrail/it/SupportAiService.java (model supplier, memory and constant tag dropped) -->
```java
@RegisterAiService
@CamelGuardrails("support")
@InputGuardrails(CamelInputGuardrail.class)
@OutputGuardrails(CamelOutputGuardrail.class)
public interface SupportAiService {
    String chat(String question);
}
```

The routes are plain Camel routes, such as the `no-ssn` route above. A few rules:

- A method-level `@InputGuardrails` / `@OutputGuardrails` replaces the interface-level one. List the Camel guardrail on the method too.
- The build fails on a misuse: a blank tag, `@CamelGuardrails` without a Camel guardrail, or a Camel guardrail without `@CamelGuardrails`.
- A tag with no route of the type is not checked at build time, as routes may come at runtime. Each call then fails closed.

Native mode is supported and tested in CI, both for `@CamelGuardrails` AI services and for `langchain4j-agent` routes with `guardrailTags`.

<!-- TODO: retry/reprompt with @CamelGuardrails AI services: docs and test are in an open camel-quarkus PR (camel-main). Add a sentence once merged. Retry/reprompt through langchain4j-agent guardrailTags is already tested on camel-main (AiGuardrailRetryTest). -->

The full options are in the [extension reference](/camel-quarkus/next/reference/extensions/ai-guardrail.html).

## Kamelet: `ai-guardrail-source`

<!-- TODO release: keep this section only if ai-guardrail-source (camel-kamelets PR 3416) ships in camel-kamelets 4.25.0; then use: The [`ai-guardrail-source`](/camel-kamelets/next/ai-guardrail-source.html) Kamelet in `camel-kamelets` 4.25 wraps the component for YAML routes. The steps after it are the guardrail: -->
<!-- TODO kamelets PR 3416: its test route ai-guardrail-route.yaml needs the same (?s) regex fix as below; without (?s) a multi-line prompt with an SSN passes. -->

The `ai-guardrail-source` Kamelet (pending release in `camel-kamelets` 4.25) wraps the component for YAML routes. The steps after it are the guardrail:

<!-- source: camel-kamelets PR 3416 tests/camel-kamelets-itest/src/test/resources/aiguardrail/ai-guardrail-route.yaml (route "no-ssn", id dropped, regex fixed with (?s) as in the component doc) -->
```yaml
- route:
    from:
      uri: "kamelet:ai-guardrail-source"
      parameters:
        name: "no-ssn"
        type: "input"
        tags: "support"
      steps:
        - choice:
            when:
              - simple: "${body} regex '(?s).*\\b\\d{3}-\\d{2}-\\d{4}\\b.*'"
                steps:
                  - setHeader:
                      name: "CamelAiGuardrailOutcome"
                      constant: "failure"
                  - setHeader:
                      name: "CamelAiGuardrailMessage"
                      constant: "SSN is not allowed"
            otherwise:
              steps:
                - setHeader:
                    name: "CamelAiGuardrailOutcome"
                    constant: "success"
```

A `langchain4j-agent` with `guardrailTags: support` then runs it. The Kamelet also takes `order`, `guardrailTimeout`, `concurrency`, `queueCapacity` and `implicitSuccess`.

## Good to Know

- **Text only.** A prompt that is not a single text (for example text and an image) and an answer with no text (only tool calls) fail closed.
- **Set the outcome last.** An HTTP call with `throwExceptionOnFailure=false`, or a `success` set before a step whose failure a `doCatch` catches, lets the text pass.
- **Order the blockers first.** A masking route before a blocking route hides the text from the blocker.
- **Inline agents only.** `guardrailTags` works when Camel creates the agent (`agentConfiguration` or `provider`).
- **Support level.** The component and the extension are Preview.

## Use It in Your Project

<!-- TODO release: confirm the versions; add "and the Kamelet in camel-kamelets 4.25.0" if it ships. -->
The component ships in Apache Camel 4.25 and the extension in Camel Quarkus 4.1.0.

1. Add `camel-ai-guardrail` and write a route from `ai-guardrail:name?type=input&tags=support`.
2. Set `guardrailTags=support` on the `langchain4j-agent` endpoint, or attach `CamelRouteInputGuardrail` / `CamelRouteOutputGuardrail` to your AI service.
3. On Quarkus, add `camel-quarkus-ai-guardrail`. For a Quarkus LangChain4j AI service, also add `quarkus-langchain4j-core` and a model provider, then use `@CamelGuardrails` with `CamelInputGuardrail` / `CamelOutputGuardrail`.

Your policy is now a route. Change it like any other route.
