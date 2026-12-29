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
- ~~The v1 failure list does not exist yet.~~ Defined in section 2 (2026-12-29).
- Is latency a failure? After how long? Who decides the threshold?
- Is a success-status response that is useless (empty body, cut off midway, malformed) a failure? Of which class?
- Whose fault is it: ours (credentials, local network) or the provider's? The recommended action changes.
- Is the failure transient or permanent? The recommended action changes.

## 2. Glossary and policies

### Requirement × policy
A requirement is the stable need; a policy is the detail that changes. Every threshold and choice below is a **policy**: it lives in configuration and changes without changing code. The requirement is that the project lets it be configured.

### Requirements in this section
- Classify the failure of a call to an LLM provider, **including when no response arrives**.
- Classify **every attempt** and show everything that happened, even when the call ends in success. The application executes the attempts; it passes each attempt to the classifier, and the call outcome comes from the set of attempts.
- The class and the recommended action must be readable by a program, in a stable format (the gateway, the next project, will consume them).

### v1 failures
Entry criterion: a failure only gets in if it calls for a different recommended action, or requires proving something different in the classifier.

| # | Failure | Where it happens |
|---|---|---|
| 1 | Provider name does not resolve (DNS) | before leaving, on our side |
| 2 | Connection refused | while connecting |
| 3 | Timeout while connecting | while connecting |
| 4 | Timeout waiting for the response (nothing arrives) | after the request was sent |
| 5 | Connection reset midway | during the exchange |
| 6 | 401: invalid or expired key | provider response, our fault |
| 7 | 429: rate limit | provider response |
| 8 | 503 / 5xx from the provider | provider response |
| 9 | 200 with empty body | useless "success" response |
| 10 | 200 cut off midway by the connection | useless "success" response |
| 11 | 200 with malformed body | useless "success" response |
| 12 | Slow but complete response (above the configured threshold) | response arrives whole, late |
| 13 | Slow first byte | start of the response |
| 14 | 400: malformed request | provider response, our fault, permanent |
| 15 | 404: model or endpoint does not exist | provider response, our fault, permanent |
| 16 | 5xx from an intermediary (502 / 504) | proxy in front of the provider |
| 17 | 429 with "retry after N seconds" × without it | provider response |
| 18 | 200 cut off by the model's token limit | complete on the connection, incomplete text |

**Out of v1:** TLS failures (expired or invalid certificate); responses refused by the provider's content filter (the format varies by provider).
**To check:** how each provider uses each HTTP code (for example, which code signals an exceeded context limit) — check each provider's documentation when building the fake API.

### Policies (initial demonstration values, not based on measurement)
| Policy | Failures that depend on it | Initial value |
|---|---|---|
| Connect threshold | 3 | 10 s |
| Response wait threshold (nothing arrives) | 4 | 30 s |
| Slow-response threshold (arrived whole, but late) | 12 | 15 s (must be lower than the previous one) |
| First-byte threshold | 13 | 5 s |
| Recommended attempts for a transient failure | 2, 3, 4, 5, 7, 8, 16 | 3 |
| Recommended wait on 429 without a hint | 7, 17 | increasing: 1 s, 2 s, 4 s |
| Provider order for switching | 4, 7, 8, 15, 16 | provider A → provider B |
| Action ladder | all transient ones | insist on the same provider; exhausted → switch |

### Glossary
- **Call:** a request the application wants to make to an LLM, from start to end, counting every attempt up to the final outcome.
- **Attempt:** one send of that request to a provider. A call has one or more attempts.
- **Attempt error:** what went wrong in a specific attempt (for example, a 503 on the first one). It can happen even in a call that ends well.
- **Call failure:** the call ended without a useful response for the application, after all attempts. If a later attempt succeeded, there was an attempt error, but no call failure. A slow but complete response (failure 12) counts as useful: an attempt error, not a call failure.
- **Failure class:** the name of the error type, which comes with the recommended action for it. Every v1 failure gets a class; two failures may share a class if they call for the same action.
- **Recommended action:** what the project tells the application to do for a class (retry, wait N seconds, switch provider, fix the request, alert a human, just log). The project recommends; the application executes.
- **Transient failure:** may not happen again if the attempt is repeated later, with nothing changed (for example, 503, 429, timeout).
- **Permanent failure:** will happen again until something is fixed (for example, 401 with an expired key, 400, nonexistent model). Retrying unchanged never solves it.
- **Our fault × provider's fault:** ours if the cause is on the caller's side (credentials, request, local network or DNS); the provider's if it is in the provider or its infrastructure (overload, failing intermediary). Together with transient × permanent, it decides the action.
- **Policy:** a threshold or choice that changes without changing code. It lives in configuration; today's value is an example, not a rule.
- **Provider:** a service that answers LLM requests through an API. v1 considers more than one from the start.
- **Fake API:** a simulated, local provider that imitates a real provider's API and produces each v1 failure on purpose. In v1 it is the only provider the project runs against.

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
