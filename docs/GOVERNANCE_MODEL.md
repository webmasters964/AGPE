# Governance model

> AGPE | G01 | v0.3-documentation | 2026-12-25 | Contract specification candidate; runtime NOT_RUN

## Decision authority and precedence
Hard-deny policy > tenant/system restrictions > owner task scope > approved operation > agent recommendation. Allow only if all applicable constraints pass. An approval cannot override a prohibition. Unknown applicability, conflicting constraints or unverifiable identity results in hold or deny, never allow. A policy administrator proposes versioned changes; activation requires separately authorized change control and invalidates stale permits.

## Risk and authorization
| Level | Admission criteria | Required authorization |
|---|---|---|
| L0 | Bounded read-only, non-sensitive or explicitly permitted sensitive read; no external mutation | Active task scope and deterministic allow |
| L1 | Bounded reversible low-risk mutation with verified rollback/recovery and cost limits | Explicit class-level delegation in scope plus exact operation permit |
| L2 | Material change, dependency installation, database migration, external communication or elevated access | Fresh authorized human approval for exact operation plus permit |
| L3 | Irreversible/destructive effect, live financial execution, security control change or high-impact operation | Explicit owner approval, designated independent second reviewer when policy requires (default L3), adapter qualification, strict limits; otherwise deny |
Unknown effects, missing recovery capability or uncertain classification cannot be authorized by escalation alone. Hold for evidence or deny until bounded attributes and required recovery capability are established; known higher-risk operations are escalated to L2/L3. Risk category is computed from action metadata and policy; model risk suggestions are advisory. Sensitive reads may be L2. L3 does not itself grant permission to trade or bypass domain-specific controls.

## Decision function
Inputs: authenticated principal and tenant, task/scope revision, canonical operation, resource inventory/version, active policy, current fence, budget, authoritative risk attributes, evidence freshness and approval state. Outputs: decision_id, outcome, normalized risk, applicable rule IDs, reason codes, required obligations, input digest, evaluated_at, policy_version. Deterministic replay must use recorded inputs and evaluation revision.

| Outcome | Meaning |
|---|---|
| PROCEED | Policy preconditions met; gateway may evaluate permit issuance, not an effect receipt |
| NEEDS_EVIDENCE | Required information missing, stale or contradictory |
| HUMAN_APPROVAL_REQUIRED | Exact operation is eligible but lacks valid approval |
| REVISE_PLAN | Proposed approach does not meet task contract; no grant |
| BLOCKED | Hard-deny, scope or identity failure; no new dispatch authorized; prior effects still require reconciliation |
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
 Permitted --> DispatchClaimed: atomic consume and revalidate
 DispatchClaimed --> Dispatching: adapter send
 DispatchClaimed --> Verifying: proven unsent and known no effect
 DispatchClaimed --> Reconciling: claim outcome or send uncertain
 Dispatching --> Reconciling: uncertain outcome
 Dispatching --> Verifying: known receipt
 Reconciling --> Verifying: resolved outcome
 Verifying --> Verified: predicates pass
 Verifying --> Failed: predicate fails
 Verifying --> VerificationHeld: evidence indeterminate
 VerificationHeld --> Verifying: qualified evidence arrives
~~~
Lifecycle is per operation; Verified is an operation verification result, not COMPLETED task status. Task completion requires every task acceptance predicate PASS and no relevant unresolved effects. No state transition alone grants re-entry or retry. See [execution](EXECUTION_POLICY.md) for dispatch rules and [HITL](HITL_PROTOCOL.md) for approvals.

## Decision separation and precedence
Admission outcomes are PROCEED, NEEDS_EVIDENCE, HUMAN_APPROVAL_REQUIRED, REVISE_PLAN or BLOCKED. Verification results are PASS/FAIL/INDETERMINATE/NOT_RUN; operational effects are KNOWN_SUCCESS, KNOWN_NO_EFFECT, PARTIAL_EFFECT or UNCERTAIN after dispatch. Task status is a separate projection; COMPLETED and VERIFICATION_FAILED are task outcomes, not admission decisions. Use independent fields in API/UI and preserve all causal reasons.
Resolve inputs in order: authenticate and check hard denies/scope; establish authoritative resource, policy, risk and eligibility evidence; check budget; evaluate approval obligations. Failure of identity or scope is BLOCKED regardless of other missing inputs. Unknown risk/control data without a known hard deny is held; no permit. Reason list is deterministic and includes primary denial/hold and relevant secondary reasons without leaking data. Actual rule ordering and canonical fixtures are G01 work.

## G01 deterministic rule catalog
Evaluate against one authoritative snapshot, using server evaluation time and versioned evaluator rules. Rules are ordered by ascending priority, first known BLOCK is primary; accumulate all evaluable reasons without treating unavailable inputs as false. If no known block, hold in priority order (unknown prerequisites before approvals). Rule IDs are stable design identities; precedence applies to admission, not verification.

| Rule | Priority | Required predicate | Failure disposition / reason |
|---|---:|---|---|
| P01 | 10 | principal authenticated, tenant/resource tenant matches and role is active | BLOCKED / AUTH_INVALID |
| P02 | 20 | no explicit hard deny; requested action/resource/effect in current scope | BLOCKED / SCOPE_DENIED |
| P03 | 30 | schema, typed action, canonical digest and exact resolved resource valid | BLOCKED / SCHEMA_INVALID; unresolved authority -> NEEDS_EVIDENCE |
| P04 | 40 | current policy/scope/prompt contract revisions and fence equal request values; task eligible | BLOCKED / POLICY_STALE or FENCE_STALE |
| P05 | 50 | known risk class and qualified adapter capabilities satisfy policy | NEEDS_EVIDENCE / RISK_UNKNOWN if missing; BLOCKED / ADAPTER_INELIGIBLE if known insufficient |
| P06 | 60 | required evidence valid/correlated/fresh, no unresolved relevant effect | NEEDS_EVIDENCE / EVIDENCE_STALE or RECONCILIATION_REQUIRED |
| P07 | 70 | all budget components known and capacity sufficient; deadline not expired | BLOCKED / BUDGET_EXHAUSTED or DEADLINE_EXPIRED; unknown costs -> NEEDS_EVIDENCE |
| P08 | 80 | L0/L1 scope delegation or L2/L3 required exact approvals currently valid | HUMAN_APPROVAL_REQUIRED / APPROVAL_MISSING or APPROVAL_INVALID; unauthorized reviewer does not grant |
| P09 | 90 | for claim: unique unused permit, current binding, roles, expiry and reservation valid | BLOCKED / PERMIT_INVALID |
| P10 | 100 | all applicable P01–P09 pass, no hold | PROCEED (issuance/claim eligibility only) |

For issuance P09 is not applicable; every inapplicability is explicit with reason PHASE_NOT_CLAIM. P04 includes pinned prompt/schema identity and validates task phase, not automatic latest prompt activation. P08 checks approval validity for issuance and claim; consumed approval fails claim. Risk class = maximum known applicable risk class, with UNKNOWN acting as prerequisite hold unless a known hard deny applies. If data unavailable means P01/P02 cannot establish scope/identity, deny/hold without effects; do not reveal cross-tenant existence. Reasons record rule_id, phase, applicability PASS/FAIL/UNKNOWN/NA, disposition, evidence references. An authorized owner decision cannot suppress P01–P07 or P09.
