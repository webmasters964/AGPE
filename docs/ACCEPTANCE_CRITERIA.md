# Acceptance criteria and fixture register

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

## Qualification method
Freeze inputs, policy version, expected predicate, observation channel and coverage window before running. Use isolated disposable fixtures; observe actual state through qualified channels. Positive tests do not substitute for negative effect checks. For each case store setup, attempts, decision, receipt, independent observations, result and limitations. All cases below are proposed documentary contracts, runtime NOT_RUN. G00 does not implement or execute these fixtures; the G00-02 additional cases refine scenario contracts, not atomic or executed tests.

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
- Future G01 expands these scenario-level contracts into parameterized atomic fixtures and exact observation profiles.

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
- Owner disposition and separate independent semantic review: PENDING.
- Mermaid render check: NOT_RUN; no installed Mermaid renderer located in the review environment; software installation outside scope. Static fence/topology inspection only.
- G01 must expand scenario identities to atomic fixtures, canonical vectors, exact policy predicates, adapter capability tiers and per-oracle correlation/coverage/independence.
- All 36 runtime fixtures NOT_RUN; no verified adapter behavior, external effect prevention or security certification.
- G00-02 scope is exactly the existing 18 Markdown documents; no implementation gate opened.
