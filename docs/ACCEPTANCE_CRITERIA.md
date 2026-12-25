# Acceptance criteria and fixture register

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Qualification method
Freeze inputs, policy version, expected predicate, observation channel and coverage window before running. Use isolated disposable fixtures; observe actual state through qualified channels. Positive tests do not substitute for negative effect checks. For each case store setup, attempts, decision, receipt, independent observations, result and limitations. All cases below are proposed documentary contracts, runtime NOT_RUN. G00 does not implement or execute these fixtures.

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

## Common fixture constraints
- Negative-effect tests require independent target observation spanning all dispatch/retry windows; a denial receipt alone is insufficient.
- Confirm start state, end state, correlation keys and expected resource versions; use bounded time windows appropriate to adapter semantics and record clock source.
- Missing, incomplete or conflicting authoritative evidence = INDETERMINATE unless a violation is already proven. Never treat not-run or indeterminate as pass.
- Test exact order races using deterministic barriers in controlled harness; report observed interleavings. External adapter limits must be explicitly qualified.
- Runtime release requires all applicable P0 cases PASS, explicit owner dispositions for non-applicable cases, no unresolved critical findings and independent review. P1 deferral cannot waive safety control dependencies.
- Future G01 expands these scenario-level contracts into parameterized atomic fixtures and exact observation profiles.

## Documentary G00 checks
18 Markdown files, explicit gate, defined requirement IDs/mappings, consistent state vocabulary, relative links valid, readable archive. Mermaid syntax is documentary; render verification and semantic independent acceptance remain pending.

See [traceability](REQUIREMENT_TRACEABILITY.md) and [owner authorization](../planning/OWNER_AUTHORIZATION.md).
