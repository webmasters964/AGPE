# System architecture

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Boundaries and trust
~~~mermaid
flowchart TB
 U[Owner and operator UI] --> T[Task control API]
 T --> Q[Durable task coordinator]
 Q --> M[Model adapters and agents]
 M --> P[Proposal validator]
 P --> G[Policy and authorization]
 U --> H[Approval service]
 H --> G
 G --> X[Execution gateway]
 X --> D[Scoped tool adapters]
 D --> E[External systems]
 E --> V[Authoritative observers]
 V --> W[Verifier]
 Q --> S[(Durable state)]
 G --> S
 H --> S
 X --> S
 W --> S
 S --> A[Audit projection]
~~~
Agents have no direct effect credentials; model responses and external content are untrusted. The gateway is a separate trust boundary with adapter-specific credentials. The UI cannot mint permits or treat client-supplied roles as authenticated facts.

## Logical components
| Component | Owns | Must not own |
|---|---|---|
| Task coordinator | Task state, scope revision, budgets, orchestration | Independent approval issuance |
| Prompt registry/model adapter | Versioned templates, structured response validation, model provenance | Authorization decisions |
| Policy engine | Evaluation of versioned rules and input snapshot | External effects |
| Approval service | Authenticated approvals, revocation, review record | Tool credentials |
| Execution gateway | Permit lifecycle, intent/receipt, adapter dispatch | Model-generated permission |
| Evidence/verifier | Observations, predicates, verification decision | Retroactive scope changes |
| Audit and memory | Correlated immutable logical events and derived retrieval | Being sole authority for current permissions |
| UI | Task/approval/incident projections | Enforcement |

## Storage and transaction boundary
Proposed implementation: self-hosted MongoDB with a transaction-capable replica set, using unique tenant-scoped operation and idempotency keys. Two control-plane transactions are proposed: issuance reserves capacity and persists a permit; dispatch claim checks the current fence/policy/scope, resource conditions, expiry and approval, atomically consumes permit and any exact approval, and records a durable dispatch intent/outbox. Use majority durability appropriate to deployment; unknown commit outcome must be resolved by authoritative read before any retry or send. Neither transaction makes an external call atomic with the database. External side effects are outside that transaction: adapter fencing/idempotency or reconciliation is required; no universal exactly-once guarantee. Durable outbox records help dispatch/recover but do not themselves ensure exactly-once delivery. An outbox worker must respect claim ownership, deadlines and fence rules; unqualified adapters must fail closed for effects requiring enforceable remote fencing. Critical permission checks are authoritative reads, not cached projections.

Conceptual collections: tasks, scopes, policy_versions, prompts, approvals, permits, operation_intents, receipts, budget_reservations, evidence, verification_results, audit_events, outbox, memory_items. Each includes tenant, schema version and timestamps; enforce ownership and unique constraints.

## Protocol contracts
Identifiers: task_id, scope_revision, operation_id, attempt_id, approval_id, permit_id, policy_version, prompt_version, fence_epoch, evidence_id. Operation envelope and lifecycle in [execution](EXECUTION_POLICY.md); approval and decision semantics in [HITL](HITL_PROTOCOL.md) and [governance](GOVERNANCE_MODEL.md). For inter-service APIs, use the G01 service and record contracts below; unauthorized requests have no effect. Transport choice does not change policy meaning.

## Initial deployment proposal
Single self-hosted modular backend with isolated gateway process, MongoDB, browser UI; scalable worker services only after contract qualification. FastAPI/Python is a pragmatic initial option for agent orchestration, Angular for web UI, Strands/LangGraph as interchangeable candidates, Ollama/ChatGPT or other explicitly authorized model adapters. Rust gateway is an alternative for later evaluation, not a mandated second stack. No Redis. Use durable database queue/outbox and bounded workers. No dependencies are installed or selected irrevocably.

## Failure modes
| Failure | Handling |
|---|---|
| Model unavailable or invalid schema | Bounded retry for proposal only; hold task, no permit |
| Policy store unavailable | Deny effects; hold, alert |
| Crash before external dispatch | Inspect durable intent; dispatch only if valid and proven unsent |
| Crash after possible dispatch | UNCERTAIN; reconcile via authoritative adapter query before retry |
| Kill switch | Increment fence, revoke pending permits; prevent new dispatch, reconcile in-flight effects |
| Observer unavailable | Verification INDETERMINATE; no completion |

See [security](SECURITY_MODEL.md), [memory](MEMORY_MODEL.md) and [acceptance](ACCEPTANCE_CRITERIA.md).

## Control-plane and remote boundary
Model proposal, admission decision, permit issuance, dispatch claim, external send, external application, receipt and verification are distinct events. Claim is the local authorization linearization point, not proof the remote service has applied the action. A stop or policy change after claim but before send must prevent a not-yet-sent action when detectable; use resource-side conditional/fencing semantics for classes whose safety requires that guarantee. Without such support races after claim are possible and are reconciled as in-flight; do not advertise hard remote cancellation.
For control-plane transaction ambiguity, recover by deterministic IDs and authoritative majority reads; do not allocate a fresh permit or retry external effects merely because the client saw a timeout. Worker claim and recovery owner are explicit, lease expiry alone is not proof of no send. See [execution policy](EXECUTION_POLICY.md).

## G01 service and record contract
Protocol version AGPE/1. Logical methods below are design identifiers, not implemented endpoints. Every authenticated request includes request_id, schema_version, correlation_id, authenticated tenant and principal derived from trusted transport, task_id where applicable, expected_revision for state transitions, and deadline_ms for time-bound requests. Client-supplied actor/tenant claims are ignored or rejected; no client may set authoritative status. Responses contain request_id, correlation_id, status, committed_revision if confirmed, typed result or stable error and retry disposition. Unknown response outcome is not proof of rollback.

| Method | Owning service | Input payload | Authoritative result / constraint |
|---|---|---|---|
| task.create / task.amend | Coordinator | objective, resource scope, budget bounds, acceptance IDs; expected scope revision on amend | New task/scope revision; approval of amendment is separate authority; never mutate previous version |
| proposal.submit | Validator | invocation_id, proposed summary, schema/prompt version | Immutable validated proposal or SCHEMA_INVALID; no permit |
| policy.evaluate | Governance | resolved operation and authoritative input snapshot | rule decision and digest; not a grant |
| approval.request / approval.decide / approval.revoke | Approval service | attempt digest/request version; authenticated review disposition | immutable decision event + revision; eligible roles and nonce enforced |
| permit.issue | Gateway | decision_id, operation/attempt digest, approval ID when required | permit and reservation IDs; atomic issuance |
| dispatch.claim | Gateway | permit ID, expected intent/fence, worker identity | committed claim or denial/UNKNOWN_COMMIT; no tool effect in transaction |
| receipt.reconcile | Gateway/observer | external correlation, attempt, effect evidence | versioned receipt class; unresolved effects retained |
| evidence.append / predicate.evaluate | Observation/verifier | profile ID, observation record; frozen predicate ID | immutable evidence or predicate result; no new scope |
| control.pause / control.resume | Control service | authorized scope, expected fence, reason | fence revision; resume requires reconciliation and revalidation |
| release.activate | Release authority | candidate version, evidence, approval, expected active revision | new pinned revision, stale permits blocked |

## Record ownership and uniqueness
| Record | Required unique scope/key | Transition guard |
|---|---|---|
| Task/scope | tenant_id + task_id + scope_revision | owner-approved amendment, monotonic revision |
| Invocation/proposal | tenant_id + invocation_id; proposal_id | task/scope/fence/deadline and pinned versions |
| Operation/attempt | tenant_id + operation_id + attempt_id | immutable canonical digest; one intent per attempt |
| Approval/review | tenant_id + approval_id; approval_id + reviewer_id | immutable request + distinct reviewer, CAS revision |
| Permit/reservation | tenant_id + permit_id; immutable lifetime issuance identity and claim uniqueness per tenant/task/operation/attempt; reservation identity per bound dimension/window | checked capacity, expiry, fence, terminal consumption; historical issuance survives terminal state |
| Receipt/evidence | tenant_id + receipt_id/evidence_id | immutable version and causal reference; conflict retained |
| Audit/outbox | tenant_id + stream_id + sequence; event_id | append with committed transition, deduplicated consumer |

Proposed integers: exact safe range up to 2^53-1, nonnegative for revisions/counters/date ms; signed money only where a typed settlement adjustment permits it. Currency/unit and budget window must be explicit. Unknown fields, duplicate keys and unsupported versions fail closed. Canonical wire operation in [execution](EXECUTION_POLICY.md#g01-canonical-operation-contract) is a subset of service envelope.
## Transaction and retry contract
Use compare-and-swap on expected revision/fence and authoritative durable recovery snapshots, not read-then-write alone. A multi-record transaction must check/update shared reservation and active-claim uniqueness; serialize conflicting claims at a common authoritative record. Persist deterministic request/intent IDs before dispatch. Error families: AUTH_INVALID or SCOPE_DENIED (never retry without changed authority), VERSION_CONFLICT (refresh, new decision), SCHEMA_INVALID (proposal repair only), EVIDENCE_MISSING (collect evidence), APPROVAL_REQUIRED (review), BUDGET_EXHAUSTED (hold), UNKNOWN_COMMIT (resolve same identity), UNCERTAIN_EFFECT (reconcile only). Retry does not imply re-send.

## G01-Q01 transactional boundaries
ISSUE and CLAIM are distinct linearization points with a common global authorization guard plus exact tenant/task, reservation, index and budget-window conflict records as needed. ISSUE checks current task, phase, policy and fence, risk, approval eligibility and capacity; reserve once per stable reservation ID. CLAIM additionally ensures permit unused, reservation active, approval unconsumed and eligible, strict deadlines and intent uniqueness. Commit consumes grant/permit and persists claim/intent/outbox and correlated audit atomically, or none. An uncertain commit is neither success nor rollback: reread exact IDs from authoritative durable state and classify committed, proven aborted, or UNKNOWN; no dispatch without proven committed claim and current send checks.
Use opaque operation/attempt IDs and atomic uniqueness; a same request ID with different canonical request fingerprint is a conflict, never a replay success. Idempotent response replay is allowed only for the same authenticated tenant/principal, current authorized scope, immutable payload and exact logical-operation owner; never replay an external send. Persist replay result and expiry/retention policy independently of permission validity. Recheck remote version/fence through qualified adapter where required; local commit cannot make a remote mutation atomic.

## G01-Q02 record and observation joins
Persist request_id plus invocation_id/proposal_id even when operation/attempt IDs are not issued yet; a denied pre-admission proposal uses this causal key plus resolved permitted scope, not invented permit/intent IDs. Source joins use tenant_id, task_id and causal request_id at ingress; when issued, operation_id, attempt_id, decision_id, permit/approval/intent/receipt IDs join authoritative state. External adapter effects join via resource_id and external logical key plus qualified provider correlation; if attempt-specific source cannot distinguish equivalent retries, do not infer attempt-level effect count from aggregate evidence. Fixture observer has separately scoped read access, not actor credentials.
For unavailable stores, independently record fault interval and attempted operation (OP12); OP02/OP03 dependency evidence may be captured before outage/after restore or as an independently recorded availability gap. Never pretend unavailable primary state was read. Output a hold decision/claim absence from a surviving control stream or mark fixture INDETERMINATE if unavailable. A no-send predicate requires independent egress/dispatch coverage through the request/reconciliation horizon (OP12), not a provider receipt absence. Actual no-effect additionally requires OP06.

## IR01-R01 control serialization
**F04/F05.** Normative v1 uses one durable global authority guard with monotonic safe-integer generation (the canonical scalar fence_epoch) and a separate monotonic transaction revision. Every ISSUE and CLAIM transaction conditionally updates the same guard revision and checks its generation plus authoritative global/tenant/task paused states, policy, scope, approval/role, dependency and evidence revisions. Every pause/stop/resume, authority/policy/scope/role/approval change, dependency verification/effect/settlement change or evidence revision affecting an admission must participate in this same guard-write ordering, along with its exact record changes. Guard revision increments on every participating commit; generation advances on every stop/pause/resume (even local) and externally invalidating authority changes such as policy activation, scope or role revocation, and approval revocation. Normal grant creation, claim consumption, reservation/settlement, verification and evidence updates advance guard revision but not generation unless they separately revoke authority; individually bound revisions still require revalidation. This prevents a claim from invalidating its own generation. It never resets or wraps; exhaustion holds all effects pending separately approved migration. A local stop conservatively invalidates unused permits in other scopes too; fresh issuance only for currently eligible non-paused scope. This is a deliberate safety-first serialization design, not a throughput target.
A competing guard change must force transaction conflict/retry from fresh authoritative data, not allow a stale read-only snapshot. Shared reservation/active claim uniqueness and budget-window conflicts remain mandatory in the same transaction. Example tenant stop vs claims in two distinct tasks: if stop commits first, stale claim CAS fails and fresh attempt sees stopped scope; if claim commits first, prior intent is in-flight, stop bars next claim and detectable unsent send; no retroactive cancellation inference. Repeat for global stop, local pause, role revoke and resume. Send checks current authoritative generation and applicable stop states, with remote fence when required; no local guard eliminates external race. Restore advances generation beyond known durable high-water mark; if not provable, hold and reconcile until safe new generation under separate authority. Dependency/evidence revisions are bound in decision records and compared against immutable approved attempt at claim. Physical database schema, durability, CAS and conflict behavior remain unimplemented and require separately authorized qualification.

## IR02-AI-R01 authority and issuance boundary

IF01–IF03: Under the existing common guard transaction, a fresh ISSUE checks no prior committed issuance for the immutable attempt and increments capacity once by creating the durable permit and exact reservation(s). Same-request lookup resolves prior outcome, not a second issue; even if its permit is terminal, do not replace it under the same attempt. Maintain lifetime issuance uniqueness within all applicable reconciliation/retention obligations; an unknown history/commit cannot authorize new issuance. CLAIM requires existing exact reservation and consumes its eligibility. Qualified terminal unused allocation release, settlement, and liability recording are authoritative guarded transitions distinct from admission. Overrun settlement must commit qualified actual even above capacity, then block further affected admissions until reconciled. See [execution](EXECUTION_POLICY.md#ir02-ai-r01-issuance-identity-and-liability). Exact storage indexes, durability, transaction failure behavior and empirical proof remain future G05/G07 work, NOT_RUN.
