# Onboarding API (Kundenbeziehung)

Reference documentation for the **FAPI 2.0 Digital Banking Onboarding API** — the
digital establishment of a customer relationship (Kundenbeziehung), from the
first click on a landing page through to a provisioned core-banking customer and
account.

Onboarding is modelled as a single, resumable server-side process identified by
a `processId`, so that a front end (web or mobile) and back-end compliance
systems can collaborate on one long-running flow of eleven steps.

## Pages

| Page | Description |
| ---- | ----------- |
| [[Scope of the Onboarding API]] | What the API covers, who provides and consumes it |
| [[Central Design Decisions]] | The stateful pipeline, naming, security, and error model |
| [[The Onboarding Pipeline]] | The eleven steps, endpoint by endpoint |
| [[Use Cases]] | The two onboarding use cases the API is designed around |
| [[Regulatory Mapping]] | Which step satisfies which regulation |
| [[Use of this spec]] | Session lifecycle, integration patterns, error handling |
| [[Appendix]] | Glossary, references, external standards |

## Rendered specification

An easy-to-read rendering of the API:

* [Onboarding API in Swagger editor](https://editor.swagger.io/?url=https://raw.githubusercontent.com/openbankingproject-ch/Open-API-Kundenbeziehung/refs/heads/main/onboardingAPI.yaml)
