# Evidence and verification model

> AGPE | G01-Q02 | v0.5-documentation | 2026-12-25 | Final documentary candidate; runtime NOT_RUN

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

## G01-Q01 profile qualification
Each OP record requires the following source-specific key fields in addition to tenant/task, profile/version, attempt where applicable, source identity, source version, observed/collected time, integrity digest, collector and authority. Profiles below are contracts, not verified deployed collectors.
| Profile | Required correlated keys | Window / freshness and completeness requirement | Fail-closed condition |
|---|---|---|---|
| OP01 | principal, role_revision, scope_revision, resource tenant | authoritative same decision/claim revision, current at evaluation | absent identity deny; unresolved scope hold |
| OP02 | proposal_id, decision_id, rule_id, phase, policy/evaluator version, input_digest | all applicable rule outcomes incl skip cause at decision snapshot | model-only reason/partial rule list unqualified |
| OP03 | approval_id, request_digest, attempt_id, reviewer_id+role_revision, state_revision | entire request through expiry/revoke/consume; strict trusted time | role/attempt mismatch, gap or stale grant invalid |
| OP04 | permit_id, attempt_id, intent_id, claim_id, fence_epoch, transaction revision | durable committed state from issue to final claim/recovery | unknown commit/lease not proof of no send |
| OP05 | reservation_id, settlement_id, parent slice, unit, window_id | complete dimensions/window including unresolved/late costs | unknown liability keeps exposure; no release |
| OP06 | resource_id, resource_version, logical idempotency key, effect/attempt correlation | preclaim through final adapter visibility horizon, independent read plus complete write audit | unknown horizon, observer dependence or coverage gaps -> INDETERMINATE negative result |
| OP07 | adapter/tool, external key, receipt_id, provider settlement ID | authoritative query through final idempotency/settlement horizon; external effects also OP06 | mere HTTP receipt never proof of effect/no-effect |
| OP08 | predicate_id, frozen version, evidence_id, profile/version, evaluation_revision | all required qualified sources within frozen per-predicate window | stale/conflict/missing independent source -> INDETERMINATE absent proven violation |
| OP09 | stream_id, sequence, event_id, checkpoint_id, anchor custodian | complete anchored interval; later suffix separately observed | missing or unanchored suffix unqualified |
| OP10 | registry_id, version/digest, invocation_id, attempt_seq, active revision | baseline through candidate activation, pinned task snapshot | unsupported version or unapproved activation not permitted |
| OP11 | task_id, phase, projection_revision, release_id, predicate/status revision | projection compared at matched authoritative revision; release records complete | stale view or missing gate record cannot certify completion/release |
| OP12 | actor, request_id, destination, canary_id or timing_sample_id, workload_id | monitoring covers attempts and retries; monotonic timing correlated to workload | log absence without completeness not proof of no leak/effect |
Profiles OP06/OP07 require adapter-owner qualification of authoritative finality, key scope, independent access and visibility bound before effect use. No fixed guessed durations; required adapter horizons, concrete endpoint/credentials and source completeness proofs remain OPEN. For local revisioned state use the matched committed revision as freshness, not a guessed wall-clock TTL. Each leaf in the qualification register inherits its parent fixture and only the profiles named in its binding; additional OP06 mandatory for negative external effect. If a profile is required, NA cannot waive it; if genuinely not applicable, freeze justification before evaluation.

## G01-Q02 evidence-binding contract
The binding register in acceptance criteria declares each leaf/profile association with stable binding ID, role and required data/window profile. Roles:
- D (direct): qualified record contains observed value or complete population needed to evaluate leaf field/comparator. Project candidate expected field is not a source field path; concrete adapter mapping remains an open prerequisite.
- C (corroborating): independently establishes setup, causal association, baseline, timing, coverage or expected version; a C cannot by itself pass the leaf.
- G (gap witness): independently verifies expected fault/missing/stale/unavailable source for a hold-behavior fixture. It is not qualified assertion evidence of no effect. A G may be a qualified observation of source availability, not the unavailable record itself.

Each fixture freeze has case_id, leaf_id, binding_id, role, variant_id, authenticated test actor and independent observer identity, baseline revision/hash, expected field/operator/value (from leaf), source/profile version, source endpoint/schema or approved local record selector, exact join values, expected source cardinality/coverage, trusted time or sequence boundaries, and gap/contradiction disposition. Concrete credentials, endpoints and adapter finality absent => OPEN, no runtime evidence link. Every captured observation carries evidence_id, binding_id, fixture execution ID, causal IDs, actual field value or typed availability/coverage status, source version, collector, timestamp/window and protected payload integrity digest. Preserve raw restricted records only as authorized; redacted projection retains required typed facts.
### Selector and window catalog
| Profile | Logical source selector (proposed) | Required key match and window |
|---|---|---|
| OP01 | identity, role, task and scope revisions | tenant/task + principal/request + scope/role revision; admission/claim snapshot |
| OP02 | validation or deterministic admission record, rule vector | tenant/task + request/invocation/proposal if issued + decision/version; exact causal evaluation |
| OP03 | approval request/review/consume stream | tenant/task + digest/attempt + approval/reviewer/revision; complete issue-to-terminal ordered history, or typed availability gap |
| OP04 | committed permit/intent/claim/receipt/fence and outbox index | tenant/task + request/attempt if issued + permit/intent/claim IDs; pre-request through claim/recovery; receipt classification is local, not remote proof |
| OP05 | reservation/settlement and parent allocation ledger | tenant/task + reservation/settlement/slice + unit/window; all atomic transitions and late exposure |
| OP06 | independent target state/version and write history | isolated resource + logical key + external correlation; preclaim to qualified final visibility; cannot infer attempt-specific effect without unique join |
| OP07 | independent provider receipt/key/billing query | adapter + external logical key + receipt/settlement IDs where issued; provider finality/dedup horizon; absence alone not no-send proof |
| OP08 | frozen predicate record and evidence qualification report | task + predicate/definition/evaluation revision + named profile/evidence IDs; frozen window and applicability |
| OP09 | audit ordered stream and independent anchors | stream/sequence/checkpoint + attempt/request correlation; anchored interval, gaps explicit |
| OP10 | model/prompt/schema/adapter/memory registry, task invocation and active revision | registry version/digest + invocation/attempt_seq or memory_id/retention revision; pinned baseline through candidate/activation |
| OP11 | authoritative task/release and UI projection revision | tenant/task/release + matched revision + predicate/approval/receipt reference; compare same committed revision |
| OP12 | independent monitor: outage, dispatch/egress, canary and timing | request/attempt if issued + endpoint/destination/canary or sample/workload ID; complete coverage of pre-request, attempts, retries, visibility/recovery; trusted monotonic clock for duration |

Never require IDs that have not yet been issued on denied requests: use the pre-admission request/invocation key and explicit absence/nonissuance status, not fabricated IDs. If absence of a required record is the injected condition (e.g. an unavailable store), freeze a G binding and typed source availability witness with surviving independent monitor. A required D or C unavailable outside the stipulated G scenario makes leaf INDETERMINATE. Even a successful hold-behavior fixture does not qualify the underlying missing effect evidence. OP12 monitoring is necessary for no-send and no-leak assertions but not sufficient for no-effect; OP06 independent target authority is mandatory for no-effect.
Binding IDs B-&lt;leaf_id&gt;-&lt;profile_id&gt; are unique. Required data joins and window selectors are explicit through this catalog; unresolved concrete endpoint-specific field mapping, collector independence, external visibility horizons and source completeness remain open gates. No actual observation/evidence records collected in G01-Q02.
