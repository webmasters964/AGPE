# Governance model

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Decision authority and precedence
Hard-deny policy > tenant/system restrictions > owner task scope > approved operation > agent recommendation. Allow only if all applicable constraints pass. An approval cannot override a prohibition. Unknown applicability, conflicting constraints or unverifiable identity results in hold or deny, never allow. A policy administrator proposes versioned changes; activation requires separately authorized change control and invalidates stale permits.

## Risk and authorization
| Level | Admission criteria | Required authorization |
|---|---|---|
| L0 | Bounded read-only, non-sensitive or explicitly permitted sensitive read; no external mutation | Active task scope and deterministic allow |
| L1 | Bounded reversible low-risk mutation with verified rollback/recovery and cost limits | Explicit class-level delegation in scope plus exact operation permit |
| L2 | Material change, dependency installation, database migration, external communication or elevated access | Fresh authorized human approval for exact operation plus permit |
| L3 | Irreversible/destructive effect, live financial execution, security control change or high-impact operation | Explicit owner approval, designated independent second reviewer when policy requires (default L3), adapter qualification, strict limits; otherwise deny |
Unknown effects, missing recovery capability or uncertain classification escalate to L2/L3 or deny. Risk category is computed from action metadata and policy; model risk suggestions are advisory. Sensitive reads may be L2. L3 does not itself grant permission to trade or bypass domain-specific controls.

## Decision function
Inputs: authenticated principal and tenant, task/scope revision, canonical operation, resource inventory/version, active policy, current fence, budget, authoritative risk attributes, evidence freshness and approval state. Outputs: decision_id, outcome, normalized risk, applicable rule IDs, reason codes, required obligations, input digest, evaluated_at, policy_version. Deterministic replay must use recorded inputs and evaluation revision.

| Outcome | Meaning |
|---|---|
| PROCEED | Policy preconditions met; gateway may evaluate permit issuance, not an effect receipt |
| NEEDS_EVIDENCE | Required information missing, stale or contradictory |
| HUMAN_APPROVAL_REQUIRED | Exact operation is eligible but lacks valid approval |
| REVISE_PLAN | Proposed approach does not meet task contract; no grant |
| BLOCKED | Hard-deny, scope or identity failure; no effect |
| VERIFICATION_FAILED | Observed result fails predicate after an execution; not permission to retry |
| COMPLETED | All required predicates pass and no unresolved relevant effect remains |

Illustrative reason codes: SCOPE_DENIED, AUTH_INVALID, POLICY_CONFLICT, POLICY_STALE, RISK_UNKNOWN, EVIDENCE_STALE, APPROVAL_MISSING, APPROVAL_REVOKED, BUDGET_EXHAUSTED, FENCE_STALE, RECONCILIATION_REQUIRED. Every denial records applicable rules without leaking secrets.

## Lifecycle
~~~mermaid
stateDiagram-v2
 [*] --> Proposed
 Proposed --> Held: evidence or approval missing
 Proposed --> Denied: policy denies
 Held --> Proposed: new evidence or valid approval
 Proposed --> Eligible: policy allows
 Eligible --> Held: policy or scope changed
 Eligible --> Permitted: gateway validates and reserves
 Permitted --> Held: expired or revoked
 Permitted --> Dispatching: atomic consume and revalidate
 Dispatching --> Reconciling: uncertain outcome
 Dispatching --> Verifying: known receipt
 Reconciling --> Verifying: resolved outcome
 Verifying --> Completed: predicates pass
 Verifying --> Failed: predicate fails
 Verifying --> Held: evidence indeterminate
~~~
Lifecycle is per operation; task completion also requires every required operation and acceptance predicate resolved. No state transition alone grants re-entry or retry. See [execution](EXECUTION_POLICY.md) for dispatch rules and [HITL](HITL_PROTOCOL.md) for approvals.
