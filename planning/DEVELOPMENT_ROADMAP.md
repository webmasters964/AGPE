# Development roadmap

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Delivery phases
| Gate | Deliverable | Exit condition | Status |
|---|---|---|---|
| G00 | Foundation documents | Owner review and disposition of baseline | Candidate prepared |
| G01 | Detailed contracts and threat model | Schemas, canonical digest vectors, policy rule predicates, observation profiles and frozen fixtures | Not authorized |
| G02 | Policy/authorization design and implementation | Deterministic rule evaluation, deny/race fixture pass | Not authorized |
| G03 | Model/agent orchestration | Typed proposal contracts, adapter compatibility, bounded scheduling | Not authorized |
| G04 | HITL workflows | Authenticated approvals, exact binding, revocation and UI tests | Not authorized |
| G05 | Execution gateway | Atomic permit, fencing, budgets, idempotency and crash recovery | Not authorized |
| G06 | Evidence/verification | Independent observations, predicate evaluation and completion gate | Not authorized |
| G07 | Durable memory/audit | Integrity checks, recovery and tenant/privacy qualification | Not authorized |
| G08 | Learning pipeline | Versioned proposals and regression/activation gates | Not authorized |
| G09 | Integration and acceptance | Applicable P0 cases pass, independent review, owner disposition | Not authorized |
| G10 | Deployment and operations | Approved environment, restore drill, security and operational readiness | Not authorized |

G02–G08 implementation requires additional explicit owner authorization beyond G01 design approval. Sequence may overlap only within approved parallel scope; integration dependencies remain mandatory.

~~~mermaid
flowchart LR
 G00 --> G01 --> G02 --> G03 --> G04 --> G05 --> G06 --> G07 --> G08 --> G09 --> G10
~~~

## Pilot progression
Read-only local tasks → synthetic approval and negative fixtures → reversible sandbox writes → crash/reconciliation tests → controlled external adapters (separate permission). Do not move directly from sandbox success to production or live trading. Runtime qualification and environment approval are distinct.

## Estimate policy
No unsupported time or subscription-throughput commitment. At G01 estimate effort from atomic fixture count, adapter complexity, available execution environment and actual measured session throughput. Track active effort, blocked time, review time and cost separately. Subscription usage and quotas depend on provider terms and capabilities.

See [implementation plan](IMPLEMENTATION_PLAN.md) and [owner gates](OWNER_AUTHORIZATION.md).
