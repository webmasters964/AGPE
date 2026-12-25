# Agent contracts

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Shared envelope
Every agent invocation receives tenant_id, task_id, scope_revision, invocation_id, role, allowed capabilities, deadline, budget slice, prompt_version, input evidence IDs and schema version. Server derives principal and role; agent cannot alter them. Output contains invocation_id, structured proposal (or observation/assessment), referenced evidence, uncertainty, outcome classification and correlation IDs. Reject stale revisions, cross-tenant references and unknown schema.

## Contract matrix
| Agent | Inputs | Output | Permission boundary |
|---|---|---|---|
| Planner | Objective, scope, predicates | Dependency graph, operation proposals | No execution or approval |
| Research | Bounded questions, source scope | Observation proposals/evidence references | Read operations through gateway only |
| Critic | Plan, evidence | Counterexamples, materiality, recommendations | Cannot change scope or predicates |
| Risk | Operation and resource attributes | Risk suggestions, impact, recovery limits | Cannot reduce deterministic risk |
| Governance assistant | Policy view and proposals | Rule candidate explanation | No permission issuance |
| Executor assistant | Eligible proposed operation | Typed call proposal, receipt reference | No direct credentials; gateway dispatch only |
| Verifier | Frozen predicates, evidence and receipts | PASS/FAIL/INDETERMINATE per predicate | Cannot manufacture observations or revise expectations |
| Learning | Redacted failures, metrics | Candidate improvement and evaluation plan | Cannot activate changes |
| Coordinator | Durable task state | Scheduling and status projection | Cannot bypass policy or approve |

## Collaboration and independence
Coordinate via immutable proposal/evidence IDs, not mutable chat transcripts. Every dependency has required status and scope revision. Conflicting recommendations are retained, not merged into fake consensus. A critic may be another model or role, but same-model rephrasing is not independent evidence. Independent verification requires observation channels and credentials not controlled by the executor; human review when available and material.

## Budget and scheduling
Coordinator reserves bounded token, operation, cost and elapsed-time budgets. Child tasks inherit narrower scope and budget allocations; aggregate reservations must fit parent. No child can delegate a permission beyond its own identity. Model retries are bounded; errors or timeouts return typed statuses. Late agent output is rejected if task revision, deadline or fence changed.

## Failure contracts
INVALID_INPUT, SCHEMA_INVALID, TOOL_DENIED, EVIDENCE_MISSING, MODEL_UNAVAILABLE, DEADLINE_EXPIRED, BUDGET_EXHAUSTED, CANCELLED, UNCERTAIN_EFFECT, VERIFICATION_FAILED. Distinguish no-effect errors from possibly-effectful errors; only gateway/authoritative observer can attest no effect. Agent suggestions never count as receipts.

See [prompt templates](PROMPT_ENGINE.md) and [architecture](ARCHITECTURE.md).

## Invocation and late-result discipline
The coordinator allocates a durable invocation identity, parent allocation, scope revision, active fence and monotonically increasing attempt sequence. The validator binds outputs to that identity and schema. A late, duplicated or wrong-role output may be retained as redacted diagnostic evidence but cannot schedule new operations or overwrite a newer authoritative state.
Child reservations transfer from the parent allocation rather than double counting or granting additional capacity; unresolved child consumption remains charged to the parent exposure. Verification agents receive frozen predicate references and qualified observer records; they cannot select an easier oracle or change expected conditions after execution. Agent independence is a property of source/control separation and review, not just different role names or model providers.

## G01 invocation and capability contract
Required invocation fields: tenant_id, task_id, scope_revision, invocation_id, parent_invocation_id (nullable root only), attempt_seq, role_id, allowed_action_ids, resource_scope, policy_version, prompt_version, schema_version, fence_epoch, started_at_ms, deadline_ms, budget_slice_id, evidence_ids. Server issues envelope and authenticates actor independently; invocation digest and response identity are bound by coordinator state. Output response contains invocation_id, attempt_seq, observed scope/fence versions, typed role-output schema, proposal/evidence references and outcome/error. Late result is diagnostic only if current attempt, scope, schema, fence, or deadline fails; it cannot enqueue effects.
Role capability matrix: planner/critic/risk/governance-assist/learning may propose only; research may request governed read; executor-assist may propose typed effects; observer may collect separately authorized read observations; verifier may evaluate frozen predicates; coordinator schedules only. No role issues permits except deterministic gateway under control policy. Observer and verifier roles cannot own the executor's write credential. A role name does not establish authority or independence. Budget slices are transfers of bounded parent allocation; child task cannot re-delegate unused authority to a different tenant or resource.

## G01-Q01 agent result and evidence binding
Bind result to tenant, task, invocation_id, attempt_seq, scope_revision, fence_epoch, prompt/schema revision and deadline via authoritative invocation record. Unknown/nonmatching bindings cannot advance scheduling. A late result can remain diagnostic only; it cannot overwrite active proposal or permit. Record candidate evidence separately from authoritative observer records. Agent-generated receipt summaries are not independent source events. Shared observer profiles are permitted only when each leaf's resource/attempt/window matches, and no executor-controlled source is substituted. Role names, model differences and multiple agents are not independence proof.

## G01-Q02 causal evidence
Every invocation carries immutable request_id/invocation_id and pinned attempt_seq; denied proposals need not have operation IDs. Coordinator/validator records map invocation-to-proposal-to-operation only after each exists. For superseded invocation tests, use exact prior/current invocation revisions and gateway causal range through retries; no new claim linked to rejected request. A late result's diagnostic record cannot replace task state, and a separate observer's qualified control records (not agent's own output) determine negative claims. Record parent allocation before/after bounded child reservations and actual child transfers; demonstrate eligible child success at capacity boundary to avoid vacuous no-op pass.

## IR01-R01 coordinator boundary
Agents may propose a dependency graph, not assert trusted dependency completion. The gateway P04 checks [registered dependency ownership and verification](EXECUTION_POLICY.md#ir01-r01-dependencies-and-logical-ownership). Late replies, stale dependency/evidence revision or [effective fence generation](ARCHITECTURE.md#ir01-r01-control-serialization) cannot schedule a claim. Agent-provided evidence hashes/receipt labels remain diagnostic until authoritative snapshot and independent effect verification; same logical key in another task confers no replay authority.
