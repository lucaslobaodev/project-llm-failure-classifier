# Requirements — project-llm-failure-classifier

> 🇧🇷 Versão em português: [`requisitos.md`](requisitos.md)

Living document. Each section comes from a phase of a requirements-engineering study and is written before the code that depends on it. Sections not yet written are marked as pending.

## 1. Problem and scope

### Problem
People who put LLM API calls into production don't know, when a call fails, **why** it failed: was it latency, a useless response, an error on their own side or the provider's, a transient or a permanent failure? Without the reason, the system reacts blindly. It may retry something that was already processed (paying twice and duplicating the action), keep hitting a rate limit, or switch providers when the error is local.

### For whom
Developers who integrate LLM APIs into products and are accountable for them in production.

### Decisions
| Decision | Rationale |
|---|---|
| The project **classifies** the failure and **recommends** the action; it does not execute it. | The focus is understanding and classifying LLM call failures. Executing the action requires sitting in the path of every call, which brings a different scope and a different risk (whatever sits in the middle can take down the call it was meant to protect). |
| The **gateway** that executes the actions is a **separate project**, built later. | It will consume this classification; keeping them apart keeps this project small and verifiable. |
| **v1** uses only a **fake provider API** that produces failures on purpose. | Reproducible failures, one command, no API cost. |
| **More than one provider** is considered from the start. | The "switch provider" recommendation only makes sense with more than one. |
| **After v1:** call the real provider APIs **and** expose the classifier as a service with its own API. | The project stops being only a demonstration. |

### In scope (v1)
- A fake LLM provider API that triggers failures on demand.
- A classifier that, for each triggered failure, returns the failure **class** and the **recommended action**.
- Tests that check class and action for every failure on the v1 list, run with a single command.

### Out of scope (v1)
- Executing the recommended action (retry, fallback, returning an error): that is the gateway project.
- Calling real provider APIs.
- Exposing the classifier as a service to other applications.

### Success and failure (v1)
- **Success:** for every failure on the v1 list, the fake API triggers it and the classifier returns the right class and the right recommended action; all checked by tests that run with one command, at no API cost.
- **Failure:** some failure on the list comes out with the wrong class or action, or the class can only be found by reading the log by hand.

### Gaps and open questions
- **The v1 failure list does not exist yet.** It will be defined in section 2 (policies).
- Is latency a failure? After how long? Who decides the threshold?
- Is a success-status response that is useless (empty body, cut off midway, malformed) a failure? Of which class?
- Whose fault is it: ours (credentials, local network) or the provider's? The recommended action changes.
- Is the failure transient or permanent? The recommended action changes.

## 2. Glossary and policies
_Pending._

## 3. User stories
_Pending._

## 4. Quality scenarios
_Pending._

## 5. Utility tree
_Pending._

## 6. Acceptance criteria
_Pending._

## 7. Tracer bullet plan, name and stack
_Pending._
