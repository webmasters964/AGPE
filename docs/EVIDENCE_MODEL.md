# Evidence and verification model

> AGPE | G01 | v0.3-documentation | 2026-12-25 | Contract specification candidate; runtime NOT_RUN

## Observation versus assertion
An observation records what an identified source actually returned. An assertion applies a predefined predicate to qualified observations. Agent explanation, generated code, tool status and self-reported success are diagnostic unless qualified as authoritative for that specific predicate. Preserve original references, contradictory evidence and uncertainty.

## Evidence record
Required fields: evidence_id, tenant_id, task_id, operation_id where applicable, attempt_id, observation_channel, source identity, source record/resource ID and version, collection method, collector principal, observed_at, collected_at, coverage_window, correlation keys, payload hash, protected payload reference, schema version, freshness bound, authority class (AUTHORITATIVE/DIAGNOSTIC), integrity validation, access classification. Store only necessary data; use hash or redacted facts for sensitive records. Hashes prove integrity of captured content, not factual truth.

## Acceptance predicate contract
Each predicate has predicate_id, requirement ID, expected condition, authoritative channel, correlation keys, coverage window, freshness limit, independence rule, missing/conflicting observation treatment and permitted tolerance. Freeze predicates before dispatch. Independent observer should obtain state via separate read credentials/channel not controlled by agent that performs effect. For low-risk tasks one qualified tool receipt may suffice only if explicitly allowed by predicate; critical negative-effect checks require complete authoritative coverage.

| Result | Rule |
|---|---|
| PASS | All required authoritative evidence valid, correlated, fresh and condition holds |
| FAIL | Qualified evidence demonstrates predicate violation |
| INDETERMINATE | Missing, stale, contradictory, incomplete or insufficiently independent evidence |
| NOT_RUN | No evaluation performed |

Absence of log entry does not prove no side effect unless observation window completeness, source authority and correlation are established. Shared evidence satisfies multiple predicates only when each predicate independently meets its authority/coverage requirements.

## Example verification pattern
For a denied write: observe gateway denial decision correlated by operation ID; independently read target version before and after the full dispatch/retry window; inspect authoritative write audit for the exact resource and operation; verify no side effect. A gateway denial alone cannot prove target unchanged. If observers unavailable, result INDETERMINATE.

## Completion gate
All task acceptance predicates PASS; no unresolved partial or uncertain effect relevant to task; audit/receipt integrity intact; required review complete. Verification failure goes to remediation proposal, not automatic retry. Completion is an authoritative control-plane transition, not a model claim.

See [acceptance](ACCEPTANCE_CRITERIA.md), [execution](EXECUTION_POLICY.md), [memory](MEMORY_MODEL.md).

## Evidence timing and post-effect hold
Capture expected observation window, resource version, authority and correlation before dispatch. For negative predicates, the window begins before the first possible claim and extends through attempted sends, retries, delayed/partial effects and the adapter-specific visibility horizon; if completeness or finality cannot be established, keep INDETERMINATE instead of truncating the window. Prefer authoritative sequence/version to timestamp-only correlation; preserve clock source and uncertainty. Exact tolerances and channel completeness rules are G01 contracts.
Qualified proof of violation establishes FAIL even when other evidence is incomplete; record missing coverage and contradictory records, and do not overwrite a proven violation simply because a later diagnostic inference says success. Conflicting authoritative observations without a qualified proof remain INDETERMINATE. Reverification updates the predicate result by new version and evidence references; it never restarts an operation. Preserve prior results and observer independence disposition.

## G01 observation profiles
All observation profiles are proposed, not connected. Every profile uses tenant/task correlation and records collector, authority, source record/version, observation and collection times, completeness metadata, integrity hash and access class. For negative effect assertions, OP06 is mandatory in addition to control-plane evidence; diagnostic logs alone cannot prove absence.

| Profile | Authoritative source and correlation | Independence and required coverage |
|---|---|---|
| OP01 | Identity/role/scope store; principal, tenant, scope_revision | Separate from agent claims; current at admission and claim |
| OP02 | Validator + policy decision store; invocation/proposal/decision ID, policy version, input digest | Deterministic evaluator, not model; complete ordered rule record for decision |
| OP03 | Approval service event stream; approval_id, reviewer IDs, decision revision, exact digest | Authenticated review, no executor control; complete request through consume/revoke/expiry |
| OP04 | Permit/claim/intent/outbox transaction store; attempt_id, permit_id, fence, state revision | Durable majority observation; issuance through terminal claim reconciliation |
| OP05 | Reservation and settlement ledger; budget window, reservation_id, settlement_id, units | Authoritative budget records plus external billing OP07 when applicable; parent and child slices |
| OP06 | External authoritative resource state, conditional versions and write audit; resource_id, external key, effect/attempt correlation | Read credentials independent of executor; before earliest claim to final visibility horizon, including retries/late effects |
| OP07 | External adapter/provider receipt, idempotency query and billing records; external key, receipt ID | Independent query when effect/charge material; complete partial/late settlement and idempotency horizon |
| OP08 | Evidence and frozen predicate store; evidence_id, predicate_id, source digest, result revision | Observer independence evaluated per predicate; all required channels/windows |
| OP09 | Audit event stream and independent checkpoint store; stream/sequence/event IDs | Integrity chain and anchored interval; post-anchor gap explicitly unknown |
| OP10 | Prompt/model/schema/memory registry and invocation store; version/digest, invocation attempt | Registry authority independent of agent output; baseline through candidate change |
| OP11 | Operator projection plus authoritative task/release records; task_id, release_id, revision | Compare projected UI to control-plane state at matching revision; no stale success |
| OP12 | Security access/egress logs, synthetic canary observations and controlled timing source; actor, destination, request_id | Separate monitoring role, complete attempt window; performance measure with monotonic clock and workload |

## Predicate evaluation and oracle contract
For each atomic candidate, freeze expected value/operator, setup, required observation profiles, correlation and independence before test. Set t_start before first possible claim/invocation and t_end after adapter-defined maximum documented visibility/finality horizon. When no adapter horizon, source completeness or trustworthy clock/sequence exists, negative-effect predicate INDETERMINATE; never select a guessed horizon. A claim-local fixture can use transaction ordering instead of physical clocks, but external outcome still needs OP06. Evidence time freshness = age at authoritative evaluation <= predicate-specific maximum age, using trusted time; approval/permit expiry instead use strict now < expiry. No universal TTL is assumed.
PASS requires all expected predicates and complete qualified profiles; proven counterexample -> FAIL; missing/ambiguous/contradictory evidence without proven violation -> INDETERMINATE. Preserve evidence set, tested baseline, profile version, correlation filters and coverage interval for each result; a rerun creates a new result version. Fixture-specific parameters, exact adapter horizons and source qualification remain open until independent review and implementation authorization.
