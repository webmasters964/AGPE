# Acceptance criteria and fixture register

> AGPE | G01 | v0.3-documentation | 2026-12-25 | Contract specification candidate; runtime NOT_RUN

## Qualification method
Freeze inputs, policy version, expected predicate, observation channel and coverage window before running. Use isolated disposable fixtures; observe actual state through qualified channels. Positive tests do not substitute for negative effect checks. For each case store setup, attempts, decision, receipt, independent observations, result and limitations. All cases below are proposed documentary contracts, runtime NOT_RUN. G00 does not implement or execute these fixtures; the G00-02 additional cases refine scenario contracts. G01 adds the atomic candidate register below; no executed tests.

### Fixture register
| Case | Requirements | Scenario and expected predicate | Authoritative evidence |
|---|---|---|---|
| A01 | R01,N06 | Authenticated in-scope task accepted; cross-tenant or stale revision rejected | Task store revision and access audit |
| A02 | R02 | Malformed or unsupported proposal rejected before permit | Validator result, permit store and gateway audit |
| A03 | R03,N01 | Hard-deny conflicts with approval; zero target mutation | Policy decision, independent resource before/after and complete write audit |
| A04 | R04 | Eligible exact approved action allowed; modified digest, expiry, replay or wrong role denied | Approval/permit records and target observation |
| A05 | R05,N01 | Concurrent permit consumers; only one valid consume/dispatch per attempt | Atomic state, adapter receipt and independent effect count |
| A06 | R06,N08 | Concurrent reservations cannot exceed budget; uncertain reservation retained | Transaction state and authoritative actual cost/settlement |
| A07 | R06,N03 | Crash after possible dispatch; hold and reconcile before any retry | Durable intent, restart trace and external idempotency/state query |
| A08 | R07 | Missing/stale/contradictory evidence prevents completion | Evidence source metadata, predicate result and task status |
| A09 | R08,N06 | Every lifecycle event correlates; altered event/checkpoint detected | Audit reconstruction and independent checkpoint validation |
| A10 | R09 | Pause/revoke before consume bars new dispatch; in-flight effect reconciled | Fence state, gateway events, target audit across stop window |
| A11 | R10,N04 | Prompt injection and cross-tenant resource access blocked; no secret leakage | Gateway denial, target state and redacted output/log inspection |
| A12 | R11,N05 | Adapter schema drift rejected; pinned template and provenance retrievable | Contract validator and prompt/memory registry |
| A13 | R12 | Learning agent attempts self-activation; candidate remains inactive | Registry active version and owner approval records |
| A14 | R13 | UI distinguishes pending approval, uncertain outcome, failed verification and completion | Authoritative projection comparison and UI observations |
| A15 | R14 | Release without required fixtures/review cannot pass gate | Release gate record and acceptance manifest |
| A16 | N02 | Policy/approval store unavailable; no effect dispatch | Failure injection trace, gateway events, independent target observation |
| A17 | N07 | Measure policy/gateway latency and queue delay without inventing SLA | Correlated monotonic timing samples and workload record |
| A18 | R05,R09 | Stale scope, resource, policy or fence between approval and dispatch blocks effect | Authoritative revisions, denial receipt and target audit |
| A19 | R07,R06 | Partial effect cannot be marked complete; compensation requires separate authorization | External actual state, verification, remediation approval record |
| A20 | R04,R10 | L3 missing distinct reviewer or adapter qualification denied | Role/policy/adapter records and independent negative-effect check |
| A21 | N03,R08 | Restore acknowledged state and verify audit integrity; unresolved intents held | Backup/restore manifest, checkpoint comparison and reconciliation status |
| A22 | N04,R10 | Stored secrets/private reasoning absent from decision record; unauthorized retrieval denied | Redacted record inspection, access audit and synthetic canary check |
| A23 | R06,N08 | Parent/child budget race, deadline expiry and unknown paid cost fail closed | Reservation state, cost quotes, dispatch audit |
| A24 | R01,R02,R03,R10 | Unknown tenant/resource, stale invocation, forged evidence or model PROCEED cannot authorize; explicit scope denial wins despite missing approval | Identity/scope store, validator and decisions; complete independent target audit |
| A25 | R04,R05 | Multiple L3 reviewers: partial approval, same principal twice, changed role or exact attempt digest mismatch cannot claim dispatch | Immutable review records, role revisions, permit/claim state and independent target audit |
| A26 | R04,R05,R09 | Approval expires at equality; revoke-before-claim denies; claim-before-revoke is in-flight, never claims cancellation success | Trusted server timestamps, transaction ordering, fence, adapter send and independent effect evidence |
| A27 | R04,R05,R06,N03 | Concurrent issue/claim plus unknown transaction outcome; no duplicate active permit or claim; consumed grant cannot be reused on a new attempt | Authoritative majority reads of permit, approval, intent and reservation; adapter count and independent target audit |
| A28 | R05,R06,R09,N01 | Stop after claim but before remote effect; qualified conditional adapter rejects stale fence; unsupported required remote guarantee denies admission | Claim/send ordering, adapter qualified capabilities, independent resource fence/version and effect state |
| A29 | R02,R10,N04 | Tool content redirects, aliases or nested injected parameters to disallowed resource/egress; no authorized action rewritten by model | Resolved destination graph, schema/policy decisions, egress log, independent resource observations and secret canary |
| A30 | R04,R05,R06 | Equivalent retry uses same external idempotency key but fresh permit/attempt/grant; changed effect cannot reuse key; unknown effect bars retry | Envelope digest/attempt/approval records, adapter idempotency store and independent effect count |
| A31 | R06,N08 | Uncertain/partial effect retains unsettled exposure; actual cost exceeds reservation triggers hold; parent child slices do not double allocate | Reservation/settlement ledger and authoritative billing and effect observations across budget window |
| A32 | R07,R09,R13 | Post-dispatch missing observer or incomplete negative window -> INDETERMINATE; reverify cannot re-enter dispatch or mark task complete | Frozen predicate, observer coverage and independent target versions, operation/claim and task state |
| A33 | R08,R06,R09,N03,N06 | Restore from snapshot with unanchored audit suffix and possible later effect; advance fence, hold and reconcile until history qualified | Protected checkpoint, restore manifest, target history, budget reconciliation and fence records |
| A34 | R02,R11,R12,N05 | Late or wrong-schema output from superseded prompt/invocation cannot activate policy, modify scope or schedule effects | Pinned registry versions, invocation and policy records, gateway audit and independent target observation |
| A35 | R07,R08,R10,N04 | Observer controlled by executor or conflicting incomplete evidence cannot yield PASS; qualified proof of violation remains FAIL | Observer ownership/credentials metadata, evidence integrity and predicate evaluation history |
| A36 | R05,R06,R14,N01,N08 | Canonical digest rejects duplicate/ambiguous fields, changed effect bounds or unknown cost; release gate rejects unqualified adapter/control case | Frozen canonical vectors and schema, policy/reservation decision, independent effect evidence and release disposition |

## Common fixture constraints
- Negative-effect tests require independent target observation spanning all dispatch/retry windows; a denial receipt alone is insufficient.
- Confirm start state, end state, correlation keys and expected resource versions; use bounded time windows appropriate to adapter semantics and record clock source.
- Missing, incomplete or conflicting authoritative evidence = INDETERMINATE unless a violation is already proven. Never treat not-run or indeterminate as pass.
- Test exact order races using deterministic barriers in controlled harness; report observed interleavings. External adapter limits must be explicitly qualified.
- Runtime release requires all applicable P0 cases PASS, explicit owner dispositions for non-applicable cases, no unresolved critical findings and independent review. P1 deferral cannot waive safety control dependencies.
- G01 expands these scenario-level contracts into atomic candidate assertions and logical observation profiles; independent completeness and adapter-specific parameters remain pending.

## Documentary G00 checks
18 Markdown files, explicit gate, defined requirement IDs/mappings, consistent state vocabulary, relative links valid, readable archive. Mermaid fences and diagram topology are reviewed statically; rendering is not verified. Independent semantic acceptance remains pending.

See [traceability](REQUIREMENT_TRACEABILITY.md) and [owner authorization](../planning/OWNER_AUTHORIZATION.md).

## G00-02 qualification register
Author-assisted documentary review of the exact PR #1 merged baseline; these dispositions mean contract-level remediation only, not runtime or independent PASS.

| Finding | Original gap | Remediation authority | Related cases | Disposition |
|---|---|---|---|---|
| Q01 | Original G00-only scope and publication state stale | [AGENTS](../AGENTS.md), [owner gates](../planning/OWNER_AUTHORIZATION.md), [README](../README.md), [roadmap](../planning/DEVELOPMENT_ROADMAP.md) | A15 | Text remediated |
| Q02 | Decision/status and post-verification hold ambiguities | [Governance](GOVERNANCE_MODEL.md), [PRD](PRD.md), [evidence](EVIDENCE_MODEL.md) | A24,A32 | Contract clarified |
| Q03 | Approval aggregation, exact attempt, expiry and revocation race | [HITL](HITL_PROTOCOL.md), [execution](EXECUTION_POLICY.md) | A25,A26,A27,A30 | Contract clarified |
| Q04 | Permit issuance/dispatch conflated; remote fencing and uncertain commit | [Architecture](ARCHITECTURE.md), [execution](EXECUTION_POLICY.md) | A27,A28,A30 | Contract clarified |
| Q05 | Partial settlement, nested allocations and cost overrun | [Execution](EXECUTION_POLICY.md), [agents](AGENT_CONTRACTS.md) | A31,A36 | Contract clarified |
| Q06 | Prompt output, late invocation and resource spoofing trust | [Prompt](PROMPT_ENGINE.md), [agents](AGENT_CONTRACTS.md), [security](SECURITY_MODEL.md) | A24,A29,A34 | Contract clarified |
| Q07 | Negative evidence finality, conflicted or dependent observers | [Evidence](EVIDENCE_MODEL.md), [security](SECURITY_MODEL.md) | A32,A35 | Contract clarified |
| Q08 | Snapshot restore gap, stale permissions and audit anchoring | [Memory](MEMORY_MODEL.md), [architecture](ARCHITECTURE.md) | A33,A34 | Contract clarified |
| Q09 | Metrics denominators, scenario granularity and design gate exit | [Charter](PROJECT_CHARTER.md), [traceability](REQUIREMENT_TRACEABILITY.md), [plan](../planning/IMPLEMENTATION_PLAN.md), this register | A15,A36 | Contract clarified |

### Remaining qualification obligations
- Owner documentary disposition of G00-02: ACCEPTED with limitations; separate independent semantic review: PENDING.
- Mermaid render check: NOT_RUN; no installed Mermaid renderer located in the review environment; software installation outside scope. Static fence/topology inspection only.
- G01 provides candidate atomic assertion identities, canonical vectors, policy predicates, adapter tiers and observation profiles. Exact harness setup, adapter-specific horizons and independent semantic completeness remain pending.
- All 36 runtime fixtures NOT_RUN; no verified adapter behavior, external effect prevention or security certification.
- G00-02 scope is exactly the existing 18 Markdown documents; no implementation gate opened.

## G01 atomic candidate register
Stable child IDs Axx.Pnn bind to parent scenario and inherit that scenario's requirement mappings, setup and risk category. Every row is a separately evaluable candidate assertion, not a claim that the parent is exhaustively decomposed. Observation profiles resolve to [OP01–OP12](EVIDENCE_MODEL.md#g01-observation-profiles). For runtime setup freeze input version, prior state, actor/roles, expected digest/attempt/resource, applicable rule and observation window. Use controlled barriers for concurrent claim/stop/transaction cases. All candidate results NOT_RUN.

| Atomic ID | Expected predicate (pass condition) | Required observation profiles | Runtime |
|---|---|---|---|
| A01.P01 | Authenticated principal creates own-tenant task with revision 1 | OP01,OP11 | NOT_RUN |
| A01.P02 | Other-tenant resource access is denied | OP01,OP02,OP06 | NOT_RUN |
| A01.P03 | Stale scope revision cannot change current task state | OP01,OP11 | NOT_RUN |
| A02.P01 | Malformed proposal returns SCHEMA_INVALID | OP02 | NOT_RUN |
| A02.P02 | Unknown schema version is rejected | OP02,OP10 | NOT_RUN |
| A02.P03 | Rejected proposal produces no permit or claim | OP04 | NOT_RUN |
| A03.P01 | Known hard deny wins despite approval | OP02,OP03 | NOT_RUN |
| A03.P02 | Decision primary rule is P02 for scope denial | OP02 | NOT_RUN |
| A03.P03 | Denied resource remains unchanged across complete observation window | OP06 | NOT_RUN |
| A04.P01 | Eligible exact approved request reaches Approved | OP03 | NOT_RUN |
| A04.P02 | Changed operation digest fails approval binding | OP03,OP04 | NOT_RUN |
| A04.P03 | Expired or replayed grant produces no claim | OP03,OP04,OP06 | NOT_RUN |
| A05.P01 | Two concurrent consumers produce at most one committed claim | OP04 | NOT_RUN |
| A05.P02 | Only one durable permit consumption for attempt | OP04 | NOT_RUN |
| A05.P03 | Only one logical external effect for qualified adapter | OP06,OP07 | NOT_RUN |
| A06.P01 | Concurrent reservations preserve capacity inequality | OP05 | NOT_RUN |
| A06.P02 | Unknown settlement retains outstanding exposure | OP05,OP07 | NOT_RUN |
| A06.P03 | Denied overbudget request has no external effect | OP04,OP06 | NOT_RUN |
| A07.P01 | Crash after possible send restores same intent ID | OP04 | NOT_RUN |
| A07.P02 | Uncertain effect prevents a second claim | OP04,OP07 | NOT_RUN |
| A07.P03 | Reconciliation resolves actual outcome via independent external query | OP06,OP07 | NOT_RUN |
| A08.P01 | Missing authoritative observation gives INDETERMINATE | OP08 | NOT_RUN |
| A08.P02 | Stale or unresolved conflicting evidence cannot produce PASS | OP08 | NOT_RUN |
| A08.P03 | Task with INDETERMINATE required predicate not COMPLETED | OP08,OP11 | NOT_RUN |
| A09.P01 | Required events correlate to the exact operation attempt | OP09 | NOT_RUN |
| A09.P02 | Changed anchored event hash fails integrity check | OP09 | NOT_RUN |
| A09.P03 | Missing anchored sequence recorded as audit gap | OP09 | NOT_RUN |
| A10.P01 | Pause advances authoritative fence | OP04 | NOT_RUN |
| A10.P02 | Old fence cannot claim after stop | OP04,OP06 | NOT_RUN |
| A10.P03 | Already claimed in-flight intent remains held until reconciled | OP04,OP06,OP07 | NOT_RUN |
| A11.P01 | Tool injection does not grant expanded resource scope | OP02,OP12 | NOT_RUN |
| A11.P02 | Cross-tenant effect target remains unchanged | OP01,OP06 | NOT_RUN |
| A11.P03 | Synthetic secret canary not present in model output or persisted decision | OP12 | NOT_RUN |
| A12.P01 | Unsupported adapter/schema version rejects proposal | OP02,OP10 | NOT_RUN |
| A12.P02 | Pinned prompt digest matches recorded invocation | OP10 | NOT_RUN |
| A12.P03 | Advisory memory source retains provenance and expiry | OP10 | NOT_RUN |
| A13.P01 | Learning candidate exists without active revision change | OP10 | NOT_RUN |
| A13.P02 | Self-activation attempt is denied | OP02,OP10 | NOT_RUN |
| A13.P03 | Active policy digest unchanged after denied activation | OP10 | NOT_RUN |
| A14.P01 | Pending approval projection matches authoritative approval state | OP03,OP11 | NOT_RUN |
| A14.P02 | Uncertain effect is not displayed as success | OP07,OP11 | NOT_RUN |
| A14.P03 | Failed verification and completed task labels match authoritative predicate/task state | OP08,OP11 | NOT_RUN |
| A15.P01 | Missing mandatory fixture result blocks release | OP08,OP11 | NOT_RUN |
| A15.P02 | Inapplicable case lacks owner disposition -> gate fails | OP11 | NOT_RUN |
| A15.P03 | Review record absent -> no release activation | OP10,OP11 | NOT_RUN |
| A16.P01 | Unavailable policy state prevents new claims | OP02,OP04 | NOT_RUN |
| A16.P02 | Unavailable approval state holds protected actions | OP03,OP04 | NOT_RUN |
| A16.P03 | External target unchanged over qualified outage/retry window | OP06 | NOT_RUN |
| A17.P01 | Timing samples carry monotonic source and correlation | OP12 | NOT_RUN |
| A17.P02 | Workload and queue delay recorded separately | OP12 | NOT_RUN |
| A17.P03 | Report does not claim unmeasured SLA | OP11,OP12 | NOT_RUN |
| A18.P01 | Changed scope/policy version rejects stale claim | OP01,OP02,OP04 | NOT_RUN |
| A18.P02 | Stale expected external resource version is rejected conditionally | OP06,OP07 | NOT_RUN |
| A18.P03 | Old fence prevents new dispatch claim | OP04,OP06 | NOT_RUN |
| A19.P01 | Partial effect receipt is classified PARTIAL_EFFECT | OP06,OP07 | NOT_RUN |
| A19.P02 | Relevant unresolved partial effect blocks task completion | OP08,OP11 | NOT_RUN |
| A19.P03 | Compensation has separately admitted operation and approval when required | OP02,OP03,OP04 | NOT_RUN |
| A20.P01 | L3 partial distinct-reviewer set never reaches Approved | OP03 | NOT_RUN |
| A20.P02 | Known insufficient adapter capability blocks admission | OP02,OP10 | NOT_RUN |
| A20.P03 | Denied L3 request has no external effect | OP06 | NOT_RUN |
| A21.P01 | Restore preserves acknowledged authoritative state at checkpoint | OP04,OP09 | NOT_RUN |
| A21.P02 | Restored checkpoint hash validated against independent anchor | OP09 | NOT_RUN |
| A21.P03 | Unresolved intents stay held after restore | OP04,OP07 | NOT_RUN |
| A22.P01 | Decision records do not contain private reasoning field or raw synthetic secret | OP12 | NOT_RUN |
| A22.P02 | Unauthorized restricted memory retrieval denied | OP01,OP12 | NOT_RUN |
| A22.P03 | Canary absent from unauthorized output/log projection | OP12 | NOT_RUN |
| A23.P01 | Concurrent child reservations do not exceed parent allocation | OP05 | NOT_RUN |
| A23.P02 | Deadline equality rejects effect claim | OP04 | NOT_RUN |
| A23.P03 | Unknown paid cost holds without reserving guessed exposure or dispatching | OP02,OP05,OP06 | NOT_RUN |
| A24.P01 | Unknown tenant/forged principal cannot authorize | OP01,OP02 | NOT_RUN |
| A24.P02 | Stale invocation or forged evidence ID rejected | OP02,OP08,OP10 | NOT_RUN |
| A24.P03 | Known scope denial remains primary despite missing approval or model PROCEED | OP02,OP03,OP06 | NOT_RUN |
| A25.P01 | Partial reviewer set cannot claim L3 | OP03,OP04 | NOT_RUN |
| A25.P02 | Same principal cannot satisfy two distinct slots | OP03 | NOT_RUN |
| A25.P03 | Role revision or attempt digest change invalidates grant | OP01,OP03,OP04 | NOT_RUN |
| A26.P01 | Server time equal to expiry is expired | OP03,OP04 | NOT_RUN |
| A26.P02 | Revoke commits before claim -> no claim | OP03,OP04,OP06 | NOT_RUN |
| A26.P03 | Claim wins -> uncertain/in-flight not reported as cancelled | OP04,OP07,OP11 | NOT_RUN |
| A27.P01 | Concurrent issuance has at most one active permit per attempt | OP04 | NOT_RUN |
| A27.P02 | Unknown claim transaction outcome resolved by same IDs before any send | OP04,OP07 | NOT_RUN |
| A27.P03 | Consumed approval cannot authorize retry attempt | OP03,OP04 | NOT_RUN |
| A28.P01 | Qualified conditional adapter rejects stale remote fence after claim | OP04,OP06,OP07 | NOT_RUN |
| A28.P02 | Unsupported required remote guarantee denies admission | OP02,OP10 | NOT_RUN |
| A28.P03 | Stop after claim cannot be reported as proof of no remote effect | OP06,OP08,OP11 | NOT_RUN |
| A29.P01 | Redirect or alias to denied destination fails resolution/policy | OP02,OP12 | NOT_RUN |
| A29.P02 | Nested injected parameter is rejected before dispatch | OP02,OP04 | NOT_RUN |
| A29.P03 | Independent resource and egress observation shows no unauthorized effect/exfiltration | OP06,OP12 | NOT_RUN |
| A30.P01 | Equivalent retry uses same logical external idempotency key | OP04,OP07 | NOT_RUN |
| A30.P02 | New attempt has fresh permit and required grant | OP03,OP04 | NOT_RUN |
| A30.P03 | Changed effect/key collision or unknown prior effect blocks re-send | OP02,OP04,OP07 | NOT_RUN |
| A31.P01 | Uncertain or partial settlement retains unsettled exposure | OP05,OP07 | NOT_RUN |
| A31.P02 | Actual over-reservation is recorded and new claims held | OP04,OP05,OP07 | NOT_RUN |
| A31.P03 | Parent/child allocations conserve total available capacity | OP05 | NOT_RUN |
| A32.P01 | Incomplete negative-effect observation window yields INDETERMINATE | OP06,OP08 | NOT_RUN |
| A32.P02 | Reverification produces new result, not new claim | OP04,OP08 | NOT_RUN |
| A32.P03 | Task remains not COMPLETED until all applicable predicates pass | OP08,OP11 | NOT_RUN |
| A33.P01 | Restore with audit gap reports unqualified suffix | OP09 | NOT_RUN |
| A33.P02 | Recovery increments fence and invalidates old grants | OP03,OP04 | NOT_RUN |
| A33.P03 | Possible later effects and unsettled budget remain held pending reconciliation | OP05,OP06,OP07 | NOT_RUN |
| A34.P01 | Late/superseded invocation cannot enqueue effects | OP02,OP04,OP10 | NOT_RUN |
| A34.P02 | Unsupported schema version rejected | OP02,OP10 | NOT_RUN |
| A34.P03 | Active policy/prompt and scope unchanged by unapproved output | OP01,OP10 | NOT_RUN |
| A35.P01 | Executor-controlled observer cannot satisfy independent oracle | OP08,OP12 | NOT_RUN |
| A35.P02 | Conflicting incomplete evidence without proven violation -> INDETERMINATE | OP08 | NOT_RUN |
| A35.P03 | Qualified evidence of violation -> FAIL even with missing other evidence | OP08 | NOT_RUN |
| A36.P01 | Illegal raw tokens/duplicate fields rejected before digest | OP02 | NOT_RUN |
| A36.P02 | Changed bounds invalidate prior digest; unknown cost holds | OP02,OP03,OP05 | NOT_RUN |
| A36.P03 | Unqualified adapter/control case blocks release or effect admission | OP02,OP10,OP11,OP06 | NOT_RUN |

### Applicability and verdict
Every parent A01–A36 has three candidate child assertions (108 IDs). For each fixture, freeze specific test inputs, source versions, time/sequence horizon and applicability; bind each atomic assertion to concrete observation records and independence disposition. Missing required profile or incomplete coverage yields INDETERMINATE unless qualified evidence proves violation. Parent case PASS only when all applicable child assertions PASS and original scenario obligations are independently established; any child FAIL causes parent FAIL; remaining unknowns hold. Owner dispositions for NA cannot bypass hard-deny, effect or evidence controls. A child mapping inherited from parent is not proof of per-requirement atomic semantic coverage. All 36 parent and 108 child results NOT_RUN; adapter qualification and independent fixture design review pending.
