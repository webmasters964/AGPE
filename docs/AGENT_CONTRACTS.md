# Agent contracts

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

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
