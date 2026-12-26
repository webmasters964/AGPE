# Development roadmap

> AGPE | IR01-R02 | v0.7-documentation | 2026-12-25 | Targeted documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Delivery phases
| Gate | Deliverable | Exit condition | Status |
|---|---|---|---|
| G00-01 | Foundation documents | 18 files published, PR #1 merged; no runtime acceptance | Completed publication |
| G00-02 | Consolidated documentary qualification/remediation | PR #2 merged; owner documentary acceptance with limitations | Accepted (documentary only) |
| G01 | Detailed contracts and threat model | Specification PR #3, semantic remediation PR #4, final Q02 documentary candidate and owner/independent disposition | G01 documentary closed with limitations via Issue #6; IR01-R01 merged with owner limitations; IR01-R02 targeted candidate; independent pending |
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
Review and disposition the contract candidate with exact baseline. Independent semantic review must resolve normative rule/contract completeness, canonical-profile requirements, adapter/source qualification obligations and oracle-plan adequacy, or explicitly disposition residual documentary risks. Actual cross-language conformance, real source horizons and fixture results require later authorized empirical qualification; no claim of runtime readiness. Design closure does not activate G02. Owner must separately authorize an implementation package with exact scope, environment, budgets and acceptance criteria.

## G01-Q01 closure status
PR #3 is verified merged. The current review derives more precise leaf predicates, rule-resolution examples, exact canonical input variants and profile qualification conditions, preserving existing document and parent IDs. Exit requires owner review of the remediation, explicit disposition of independent semantics/rendering gaps, adapter schema/horizon and cross-language conformance limits. No G02 authority follows from documentary closure. Real adapter or project runtime execution requires separate implementation gates.

## G01-Q02 final candidate handoff
Stop after this documentation contribution. Next action is owner disposition and independent contract review, not another routine inventory audit. Explicit open boundaries: concrete adapter schemas and authoritative endpoints, source visibility/finality horizons, independent collector control, parser implementation and cross-language conformance, fixture parameters/barriers, Mermaid rendering and runtime qualification. These cannot be closed by re-counting Markdown or by owner documentary acceptance alone. G02 is not authorized; any implementation requires separately scoped owner authorization after disposition.

## IR01-R01 documentary versus empirical exit
**F11.** Historical G01 closure is recorded in [Issue #6](https://github.com/webmasters964/AGPE/issues/6) against exact immutable frozen commit, not a runtime readiness decision. IR01-AI was non-independent and returned for remediation; IR01-R01 is a new documentary candidate. Three separate checkpoints:
1. Independent documentary review of the exact candidate commit: evaluate normative contracts, proposed fixture predicates and qualification plans; return ACCEPTED_FOR_DOCUMENTARY_SCOPE, RETURN_FOR_REMEDIATION or HOLD_FOR_EVIDENCE with itemized limitations. No external reviewer appointed by this contribution.
2. Owner disposition of remaining documentary risks/deferred empirical items by identity, reason, prerequisite gate and owner; never generic waiver of critical unresolved contract gaps. Independent acceptance is not substituted by owner or author review. No G02 activation by disposition.
3. Only after separately scoped owner authorization: qualify parser/serialization and policy/transactions in G02/G05, adapter/source schemas, custody, external finality and completeness before any applicable adapter effect in G05/G06, then integrated applicable P0, security, performance and operational evidence in G09/G10. Without qualified source/horizon hold or deny effect; never mark absent evidence as passed. Concrete prerequisites remain NOT_RUN/OPEN and each gate retains its own approval. Documentation-only review does not require performing prohibited empirical tests.
Stop at the consolidated PR; owner verification and merge are separate decisions. No new inventory audit.

## IR01-R02 targeted handoff
The original IR01-R01 acceptance with limitations and exact merge freeze remain historical. The authorized targeted candidate addresses four residual groups from the non-independent author re-review; it does not start another inventory cycle or stage. Review [targeted traceability](../docs/REQUIREMENT_TRACEABILITY.md#ir01-r02-targeted-remediation-traceability), explicitly preserve empirical deferrals, and await separate owner disposition of the PR and eligible independent reviewer. G02–G10 NOT_AUTHORIZED; runtime NOT_RUN. No implementation or automatic merge.

## IR03-P02 proposal-only conditional pilot path

The owner has authorized a proposal PR only. The [proposed amendment](OWNER_AUTHORIZATION.md#ir03-p02-proposed-conditional-owner-led-g02-pilot-pathway) is not operative even upon documentary merge; no existing gate transitions are changed. Proposed separate A (documentary disposition/merge), B (explicit temporary OR01 independent documentary acceptance deferral), C (explicit bounded evaluator-only pilot task authorization) decisions would be required. Missing, expired, revoked, ambiguous or unverified decision means HOLD. The prior PR #10 freeze remains active until any separately accepted revised freeze; preserve earlier historical freezes and Issue #9.

| Step | Proposed transition if subsequently authorized | Stop / boundary |
|---|---|---|
| IR03-P02 | Prepare proposal for owner consideration | No merge authorization, activation or coding |
| A | Exact approved documentary amendment merge | Proposal inert; independent acceptance pending |
| B | Owner accepts OR01 temporal deferral only with finite scope/expiration | No pilot work without C |
| C | Restricted G02 isolated synthetic evaluator-only pilot authorization | No network, actual permits/effects, external credentials/spend, service, integration or G03+ work |
| Pilot exit/stop/expiry | Scoped evidence handoff and owner pilot disposition | Hold for independent semantic acceptance; no full G02 acceptance |
| Independent acceptance plus separate owner authorization | Future gate-specific decisions | Empirical and implementation gates remain mandatory |

All stages G02–G10 remain NOT_AUTHORIZED, runtime NOT_RUN, independent review PENDING_ASSIGNMENT. No safety control or runtime reviewer requirement changes; no automatic progression, waiver of empirical proof or extra review cycle.
