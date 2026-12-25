# Development roadmap

> AGPE | G01-Q02 | v0.5-documentation | 2026-12-25 | Final documentary candidate; runtime NOT_RUN

## Delivery phases
| Gate | Deliverable | Exit condition | Status |
|---|---|---|---|
| G00-01 | Foundation documents | 18 files published, PR #1 merged; no runtime acceptance | Completed publication |
| G00-02 | Consolidated documentary qualification/remediation | PR #2 merged; owner documentary acceptance with limitations | Accepted (documentary only) |
| G01 | Detailed contracts and threat model | Specification PR #3, semantic remediation PR #4, final Q02 documentary candidate and owner/independent disposition | Q01 published; Q02 authorized documentation only |
| G02 | Policy/authorization design and implementation | Deterministic rule evaluation, deny/race fixture pass | Not authorized |
| G03 | Model/agent orchestration | Typed proposal contracts, adapter compatibility, bounded scheduling | Not authorized |
| G04 | HITL workflows | Authenticated approvals, exact binding, revocation and UI tests | Not authorized |
| G05 | Execution gateway | Atomic permit, fencing, budgets, idempotency and crash recovery | Not authorized |
| G06 | Evidence/verification | Independent observations, predicate evaluation and completion gate | Not authorized |
| G07 | Durable memory/audit | Integrity checks, recovery and tenant/privacy qualification | Not authorized |
| G08 | Learning pipeline | Versioned proposals and regression/activation gates | Not authorized |
| G09 | Integration and acceptance | Applicable P0 cases pass, independent review, owner disposition | Not authorized |
| G10 | Deployment and operations | Approved environment, restore drill, security and operational readiness | Not authorized |

G01 design only is authorized; G02–G08 implementation requires additional explicit owner authorization beyond any G01 design approval. Sequence may overlap only within approved parallel scope; integration dependencies remain mandatory.

~~~mermaid
flowchart LR
 G0001[G00-01 foundation] --> G0002[G00-02 qualification]
 G0002 --> G01[G01 contracts]
 G01 --> G02 --> G03 --> G04 --> G05 --> G06 --> G07 --> G08 --> G09 --> G10
~~~

## Pilot progression
Read-only local tasks → synthetic approval and negative fixtures → reversible sandbox writes → crash/reconciliation tests → controlled external adapters (separate permission). Do not move directly from sandbox success to production or live trading. Runtime qualification and environment approval are distinct.

## Estimate policy
No unsupported time or subscription-throughput commitment. At G01 estimate effort from atomic fixture count, adapter complexity, available execution environment and actual measured session throughput. Track active effort, blocked time, review time and cost separately. Subscription usage and quotas depend on provider terms and capabilities.

See [implementation plan](IMPLEMENTATION_PLAN.md) and [owner gates](OWNER_AUTHORIZATION.md).

## G00-02 exit handoff
Documentary qualification covers the original 18 paths only. Owner review of the remediated candidate does not certify independent acceptance or runtime safety. Mermaid rendering requires an authorized available renderer or GitHub visual review; no software installation for this stage. G01 is now separately authorized for documentary specification of atomic predicate candidates, schemas, canonical vectors, observation profiles, adapter capability requirements and race fixtures. Actual adapter qualification, harness execution and implementation remain unauthorized.

## G01 closure conditions
Review and disposition the contract candidate with exact baseline. Independent semantics review must resolve rule completeness, canonical cross-language handling, resource-specific adapter horizons and atomic oracle coverage; no claim of runtime readiness. Design closure does not activate G02. Owner must separately authorize an implementation package with exact scope, environment, budgets and acceptance criteria.

## G01-Q01 closure status
PR #3 is verified merged. The current review derives more precise leaf predicates, rule-resolution examples, exact canonical input variants and profile qualification conditions, preserving existing document and parent IDs. Exit requires owner review of the remediation, explicit disposition of independent semantics/rendering gaps, adapter schema/horizon and cross-language conformance limits. No G02 authority follows from documentary closure. Real adapter or project runtime execution requires separate implementation gates.

## G01-Q02 final candidate handoff
Stop after this documentation contribution. Next action is owner disposition and independent contract review, not another routine inventory audit. Explicit open boundaries: concrete adapter schemas and authoritative endpoints, source visibility/finality horizons, independent collector control, parser implementation and cross-language conformance, fixture parameters/barriers, Mermaid rendering and runtime qualification. These cannot be closed by re-counting Markdown or by owner documentary acceptance alone. G02 is not authorized; any implementation requires separately scoped owner authorization after disposition.
