# Governance model

> AGPE | IR01-R02 | v0.7-documentation | 2026-12-25 | Targeted documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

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
Evaluate against an authoritative snapshot bound to phase, evaluation time and evaluator version. Use the G01-Q01 resolution algorithm below; it distinguishes known blocks, unavailable prerequisites and non-applicability. Rules ordered by ascending priority within a disposition class. Rule IDs are stable design identities; precedence applies to admission, not verification.

| Rule | Priority | Required predicate | Failure disposition / reason |
|---|---:|---|---|
| P01 | 10 | principal authenticated, tenant/resource tenant matches and role is active | BLOCKED / AUTH_INVALID |
| P02 | 20 | no explicit hard deny; requested action/resource/effect in current scope | BLOCKED / SCOPE_DENIED |
| P03 | 30 | schema, typed action, canonical digest and exact resolved resource valid | BLOCKED / SCHEMA_INVALID; unresolved authority -> NEEDS_EVIDENCE |
| P04 | 40 | current policy/scope/prompt contract revisions and effective fence equal request values; task and dependencies eligible | BLOCKED / POLICY_STALE or FENCE_STALE |
| P05 | 50 | known risk class and qualified adapter capabilities satisfy policy | NEEDS_EVIDENCE / RISK_UNKNOWN if missing; BLOCKED / ADAPTER_INELIGIBLE if known insufficient |
| P06 | 60 | required evidence valid/correlated/fresh, no unresolved relevant effect | NEEDS_EVIDENCE / EVIDENCE_STALE or RECONCILIATION_REQUIRED |
| P07 | 70 | phase-specific capacity/reservation check passes in every dimension; deadline not expired | BLOCKED / BUDGET_EXHAUSTED or DEADLINE_EXPIRED; unknown costs -> NEEDS_EVIDENCE |
| P08 | 80 | L0/L1 scope delegation or L2/L3 required exact approvals currently valid | HUMAN_APPROVAL_REQUIRED / APPROVAL_MISSING or APPROVAL_INVALID; unauthorized reviewer does not grant |
| P09 | 90 | for claim: unique unused permit, current binding, roles, expiry and reservation valid | BLOCKED / PERMIT_INVALID |
| P10 | 100 | all applicable P01–P09 pass, no hold | PROCEED (issuance/claim eligibility only) |

For issuance P09 is not applicable; every inapplicability is explicit with reason PHASE_NOT_CLAIM. P04 includes task-pinned prompt/schema identity, not automatic comparison to latest published prompt; current active policy, scope and fence must match. It validates task phase and prior-effect eligibility. P08 checks approval validity for issuance and claim; consumed approval fails claim. Risk class = maximum known applicable risk class, with UNKNOWN acting as prerequisite hold unless a known hard deny applies. If data unavailable means P01/P02 cannot establish scope/identity, deny/hold without effects; do not reveal cross-tenant existence. Reasons record rule_id, phase, applicability APPLICABLE or NA, evaluation outcome from the G01-Q01 enum, disposition, evidence references and skip cause. An authorized owner decision cannot suppress P01–P07 or P09.

## G01-Q01 rule resolution
Rule outcomes are PASS, FAIL_BLOCK, FAIL_HOLD, FAIL_APPROVAL, NOT_EVALUATED and NA. NOT_EVALUATED means a required prerequisite is unavailable or querying it would violate authority; it cannot become PASS or NA. NA is explicit, phase-dependent and only allowed by catalog. P10 is a derived aggregation, never an additional prerequisite or source of authority. This section governs the more general G01 catalog above when wording differs.
| Rule | Required evaluation dependency | Known violation | Unknown/untrusted input |
|---|---|---|---|
| P01 | Authenticated service identity, then scoped tenant/role | BLOCK AUTH_INVALID | BLOCK AUTH_UNAVAILABLE; stop tenant-specific lookups |
| P02 | P01 PASS, signed task scope + hard deny policy | BLOCK SCOPE_DENIED | HOLD SCOPE_UNRESOLVED; no effects |
| P03 | P01 PASS; only scoped metadata reads; schema, resource resolver and logical key binding | BLOCK SCHEMA_INVALID, RESOURCE_DENIED or KEY_COLLISION | HOLD RESOURCE_UNRESOLVED or KEY_STATE_UNKNOWN |
| P04 | P01 PASS; scope/operation references validated; trusted policy/task/fence and scoped dependency state | BLOCK POLICY_STALE, FENCE_STALE, TASK_INELIGIBLE, DEPENDENCY_INVALID/FAILED/STALE as expanded below | HOLD CONTROL_STATE_UNKNOWN, DEPENDENCY_UNKNOWN or DEPENDENCY_PENDING |
| P05 | P01–P04 required inputs established; deterministic risk attributes and adapter qualification | BLOCK ADAPTER_INELIGIBLE | HOLD RISK_UNKNOWN or ADAPTER_UNKNOWN |
| P06 | Scoped evidence/profile and prior intent state | HOLD EVIDENCE_INVALID, EVIDENCE_STALE or RECONCILIATION_REQUIRED | HOLD EVIDENCE_UNKNOWN |
| P07 | Budget ledger, trusted time, bounded units/cost, exact independent reservation binding at CLAIM | BLOCK BUDGET_EXHAUSTED, DEADLINE_EXPIRED or RESERVATION_INVALID | HOLD BUDGET_UNKNOWN or TIME_UNKNOWN |
| P08 | P01–P07 PASS/explicitly allowed NA | APPROVAL_REQUIRED APPROVAL_MISSING/INVALID for L2/L3; BLOCK SCOPE_DELEGATION_DENIED if L0/L1 delegation absent | HOLD APPROVAL_STATE_UNKNOWN (not approval granted) |
| P09 | CLAIM only; P09a scoped permit identity/terminal state after P01–P03 PASS; P09b full grant/intent/reservation checks after P01–P08 PASS and P09a PASS | BLOCK PERMIT_INVALID | HOLD CLAIM_STATE_UNKNOWN |
| P10 | All applicable prior rules PASS | Derived result below | No grant |
P09 is NA only at ISSUE; P08 must be evaluated in every phase (L0/L1 checks task delegation rather than human approval). Unsupported phase blocks. On early P01 failure, deny without accessing tenant data; remaining rules are NOT_EVALUATED except explicit phase NA. After P01 passes, evaluate other rules only where necessary inputs are authorized and known. A known P02 deny outranks missing approval; no need to query approval. Even if P02 cannot yet resolve, independent known violations such as elapsed deadline may be evaluated from already authorized facts. Never invent a FAIL for an unobserved condition.
Aggregation: choose earliest-priority observed FAIL_BLOCK; otherwise earliest-priority independent FAIL_HOLD or NOT_EVALUATED caused by independently unmet prerequisite; otherwise FAIL_APPROVAL; otherwise PROCEED only when all required rules PASS and allowed NA verified. For FAIL_APPROVAL, only P09b approval-dependent evaluation becomes NOT_EVALUATED; P09a independently observed block or hold still participates in aggregation. A dependent skip does not mask approval; independent missing prerequisites still hold. For known blocks, dependent skips never change disposition. Persist primary (rule_id,reason), ordered secondary observed failures/unknowns and skip causality; no unrelated invented reason. Gate actual issue/claim on fresh same-snapshot decision plus transaction constraints, not a historic PROCEED.
### Precedence examples
| Case | Evaluated inputs | Expected result |
|---|---|---|
| RP01 | P01 invalid; task missing | BLOCK AUTH_INVALID; no tenant reads |
| RP02 | P02 deny, P08 unknown/not evaluated | BLOCK SCOPE_DENIED |
| RP03 | P03 unknown resource, independently established deadline expired | BLOCK DEADLINE_EXPIRED |
| RP04 | Known scope; evidence unknown; approval absent | NEEDS_EVIDENCE; do not solicit approval until prerequisite resolved |
| RP05 | ISSUE: P01–P07 PASS; L2 approval missing; P09 phase NA | HUMAN_APPROVAL_REQUIRED |
| RP06 | All issue rules pass; P09 phase NA | PROCEED eligibility only |
| RP07 | Isolated synthetic rule-vector: P09a observes consumed permit while P08 current approval is supplied as a synthetic input | P09a FAIL_BLOCK PERMIT_INVALID; no lifecycle or claim assertion (see RF01) |
| RP08 | Claim control-state transaction uncertain | NEEDS_EVIDENCE/hold; resolve same intent before send |
RP cases are documentary decision contracts (NOT_RUN), linked to original fixture parents A03,A18,A24,A25,A26,A27,A36; not extra parent scenario IDs.

## G01-Q02 status and reason consistency
Use admission outcome values BLOCKED, NEEDS_EVIDENCE, HUMAN_APPROVAL_REQUIRED, PROCEED, REVISE_PLAN. In policy tables BLOCK/HOLD/APPROVAL_REQUIRED are shorthand for BLOCKED/NEEDS_EVIDENCE/HUMAN_APPROVAL_REQUIRED respectively; they are not persisted additional enums. Rule evaluation class is distinct (PASS, FAIL_BLOCK, FAIL_HOLD, FAIL_APPROVAL, NOT_EVALUATED, NA). REVISE_PLAN is a pre-admission proposal disposition, not a policy grant. Reason codes are versioned; P01 invalid actor AUTH_INVALID, unavailable trusted identity AUTH_UNAVAILABLE; P02 known deny SCOPE_DENIED; P03 mismatched logical key KEY_COLLISION; P07 strict expired deadline DEADLINE_EXPIRED; P08 missing delegation SCOPE_DELEGATION_DENIED, protected request APPROVAL_MISSING/APPROVAL_INVALID; P09 permit invalid PERMIT_INVALID. Unknown prerequisite reason remains explicit. Task COMPLETED, verification PASS and receipt KNOWN_SUCCESS never substitute for admission.
The resolution examples RP01–RP08 are evaluation-candidate cases, not actual decisions. When P01 is unavailable, enforce no unauthorized lookups and use a separate privileged test observer for the negative target check. In RP05 P09 is NA (PHASE_NOT_CLAIM). A CLAIM-specific P09b skip is NOT_EVALUATED with dependency P08; P09a still evaluates when authorized. An unknown transaction in RP08 is a gateway hold and reconciliation disposition; no new operation grant.

## IR01-R01 deterministic admission clarifications
**F01 / P09.** P09a and P09b are subchecks of P09, not new top-level rule IDs. After P01–P03 PASS, use only the caller's authorized tenant/task/operation-scoped permit lookup. P09a independently verifies existence, immutable binding to exact attempt/digest/profile, unused/unrevoked state and strict permit expiry using trusted time. A definitive invalid/missing/consumed/expired permit is FAIL_BLOCK PERMIT_INVALID; unavailable authoritative state/time is FAIL_HOLD CLAIM_STATE_UNKNOWN. No foreign existence disclosure. If lookup is forbidden or its prerequisites failed, record NOT_EVALUATED and the blocking prerequisite. P09b validates current exact grant, reservation, claim uniqueness and intent state; only evaluate after P01–P08 and P09a PASS. For P09 aggregate observed BLOCK > independent HOLD > dependent skip > PASS; record both subchecks with their evidence and skip causes. P09 remains NA on ISSUE only. No claim unless P09a and P09b PASS. P08's failure cannot hide a legally evaluated terminal permit defect. A CLAIM needing a new grant is not permission to attach it to an invalid permit; return to fresh issuance as applicable.
| Case | Authorized setup | Expected primary / secondary |
|---|---|---|
| RP09 | Revised explicit expired-permit, consumed replay and isolated combined-rule synthetic branches | See RF01 branch contracts below; never assume consumed permit implies P07 PASS |
| RP10 | Current eligible attempted claim; permit lookup unavailable; validate independent reservation/grant inputs | P09a FAIL_HOLD; earlier independent failures take precedence; see RF01/RF02 |
| RP11 | Reachable ISSUE without exact approval; separately isolated P09a PASS/P08 FAIL_APPROVAL synthetic arbitration vector | HUMAN_APPROVAL_REQUIRED; P09 NA at ISSUE; synthetic P09b skip, no lifecycle authority |
| RP12 | P01 fails; untrusted actor supplies permit identifier | BLOCKED AUTH_INVALID; no tenant permit lookup; P09 subchecks NOT_EVALUATED |
**F03 / P07.** ISSUE uses incremental admission; CLAIM checks existing exact reservation and non-overrun, not a second allocation. See [phase-specific reservation](EXECUTION_POLICY.md#ir01-r01-phase-specific-reservation). Missing definitive reservation blocks, unknown ledger/time holds; strict deadline still applies.
**F04 / P04.** Use the effective generation and control guard in [architecture](ARCHITECTURE.md#ir01-r01-control-serialization); evaluate all applicable pause/stop states. Known stale generation or stopped scope blocks (FENCE_STALE or SCOPE_DENIED); unavailable guard holds CONTROL_STATE_UNKNOWN. No cached decision authorizes a claim.
**F05 / P04.** Within the same tenant/task/current scope revision, every listed dependency must be a prior registered distinct operation in the immutable dependency graph, with authoritative verification PASS and no unresolved relevant effect (including settlement). A dependency's receipt alone is insufficient. Validate graph/ownership and dependency versions at ISSUE and CLAIM under the control guard. Definitive self/cycle/foreign/mismatched scope, omitted required edge or conclusively absent required operation blocks DEPENDENCY_INVALID without foreign metadata; definitively failed/terminal-ineligible dependency blocks DEPENDENCY_FAILED; pending/unverified/unsettled or unavailable authoritative state holds DEPENDENCY_PENDING or DEPENDENCY_UNKNOWN respectively. Known dependency revision changed since issuance blocks DEPENDENCY_STALE for that permit; fresh issuance requires full re-evaluation. Empty list allowed only if task contract has no required dependency. Never accept model scheduling or omit a required edge. See [execution identity contract](EXECUTION_POLICY.md#ir01-r01-dependencies-and-logical-ownership).
**F02 / P06.** Recompute current authoritative evidence manifest digest, verify membership/versions/correlation/freshness/contradictions independently of digest equality. Unknown or stale evidence holds, changed digest invalidates old attempt and exact approval; no automatic repair or rebind. P03 rejects unsupported schema/digest profile and key ownership conflicts under the execution contract.
These rules supersede conflicting G01-Q01/Q02 descriptions; all RP cases remain documentary NOT_RUN.

## IR01-R02 reachable-state and dependency adjudication
**RF01 — P07/P08/P09a lifecycle versus synthetic vectors.** This section governs RP07/RP09/RP10/RP11, X01/X03 and the affected supplementary variants; it does not weaken any block/hold. Fresh ISSUE requires exact approval for L2/L3 and qualified incremental capacity; the successful X01 transaction creates the active reservation and permit together. CLAIM requires an existing exact active reservation and atomically consumes permit, required grant and reservation claim eligibility. A consumed permit cannot be assumed to retain valid unconsumed claim eligibility or fresh grant. P07 checks current independently authoritative reservation/ledger, window, operation deadline and exact requested permit/attempt binding; P09a independently checks the actual permit record, expiry and unused state. P07 PASS cannot be inferred from caller metadata. If the reservation's authoritative binding cannot be established, P07 FAIL_HOLD BUDGET_UNKNOWN even if P09a also holds. P08 is evaluated only if P01–P07 PASS; otherwise NOT_EVALUATED with prerequisite IDs. P09a evaluates after P01–P03 PASS on authorized facts even if P04–P08 fail; P09b is NOT_EVALUATED unless P01–P08 and P09a pass. Aggregate earliest observed FAIL_BLOCK, then independent FAIL_HOLD, then FAIL_APPROVAL as previously defined. Scope, policy, prior-effect or other earlier known failure wins; never require a specific primary reason for a different input vector.
| Branch | Reachable setup or isolated synthetic input | Expected adjudication |
|---|---|---|
| RP09.01 / R01-A01.01 | L2 formerly eligible ISSUE, permit expiry earlier than bound reservation, approval and operation deadlines; time reaches permit expiry before claim, reservation active and other current rules P01–P08 pass | P09a FAIL_BLOCK PERMIT_INVALID primary; P09b NOT_EVALUATED(P09a); no claim |
| RP09.02 / R01-A01.02 | Consumed permit replay after prior claim proven unsent/no effect, resolved settlement, reservation claim eligibility consumed; P01–P06 pass independently | P07 FAIL_BLOCK RESERVATION_INVALID primary; P08 NOT_EVALUATED(P07); P09a FAIL_BLOCK PERMIT_INVALID secondary; P09b NOT_EVALUATED(P07,P09a); no new claim |
| RP09.03 / R01-A01.03 | **Synthetic arbitration only:** evaluator receives P01–P07 PASS, P08 FAIL_APPROVAL APPROVAL_MISSING, P09a FAIL_BLOCK PERMIT_INVALID; not a persisted reachable lifecycle, not a gateway effect fixture | BLOCKED PERMIT_INVALID primary, APPROVAL_MISSING secondary; P09b NOT_EVALUATED(P08,P09a); no eligibility grant |
| RP10.01 / R01-A02.01 | Previously eligible ISSUE; scoped permit lookup unavailable; independent authoritative reservation binding and approval inputs current, P01–P08 pass; surviving OP04 history/read observer | P09a FAIL_HOLD CLAIM_STATE_UNKNOWN primary; P09b NOT_EVALUATED(P09a); no claim; no-send only with complete qualifying history and OP12 |
| RP10.02 / R01-A02.02 | Same independent inputs and failed scoped permit lookup, **also** failed separate history observation | Same admission vector; no-send evidence INDETERMINATE, not PASS; no grant |
| RP10.03 / R01-A02.03 | Permit lookup unavailable and reservation-binding authority cannot establish association; P01–P06 pass | P07 FAIL_HOLD BUDGET_UNKNOWN primary, P08 NOT_EVALUATED(P07); P09a FAIL_HOLD CLAIM_STATE_UNKNOWN secondary; P09b NOT_EVALUATED(P07,P09a); no grant |
| RP11.01 / R01-A03.01 | L2 ISSUE, P01–P07 PASS, no exact current approval; no prior permit for proposed attempt | HUMAN_APPROVAL_REQUIRED APPROVAL_MISSING; P09 NA PHASE_NOT_CLAIM; no issuance |
| RP11.02 / R01-A03.02 | **Synthetic arbitration only:** CLAIM input vector P01–P07 PASS, P08 FAIL_APPROVAL APPROVAL_MISSING, P09a PASS; not a reachable persisted ISSUE/CLAIM state | HUMAN_APPROVAL_REQUIRED, P09b NOT_EVALUATED(P08); no eligibility grant; no claim/send assertion |
If synthetic combinations are later executed, label evaluator-only with controlled inputs, OP02 result vector and no real gateway outcome; never generate inconsistent production state. Prior-effect in-flight/unknown is separately held under P06 and does not satisfy RP09.02 setup.

**RF03 — dependency definitiveness.** On the authorized tenant/task/operation scope resolve graph and required edge set using trusted registration and dependency records. Query only permitted scoped indices: a complete authoritative scoped lookup proving required referenced ID absent is DEPENDENCY_INVALID, indistinguishable externally from a foreign/inapplicable ID. No foreign data read or existence disclosure. Missing required edge from submitted set versus referenced record absent are separate input failures; a timeout, unknown owner, incomplete index or inaccessible authoritative revision is DEPENDENCY_UNKNOWN (HOLD), never a conclusive not-found. An independently observed failed terminal predecessor is DEPENDENCY_FAILED; eligible but changed bound revision is DEPENDENCY_STALE; pending/unverified/unsettled is DEPENDENCY_PENDING. For multiple authorized dependency observations record all; within P04 dependency group order known invalid > known failed > known stale (BLOCK), then independent unknown > pending (HOLD); prior P04 policy/scope/fence/task failures retain earlier control priority. P01/P02/P03 failures still prevent unauthorized lookup. R01-B11 explicitly tests one known graph defect at a time; R01-B12 remains the distinct outage/stale case. Exact current dependency proof is required at ISSUE and CLAIM, not merely a model or receipt assertion.

## IR02-AI-R01 targeted admission clarifications

Non-independent documentary candidate, not accepted or tested. These corrections take precedence over conflicting earlier descriptions for the four recorded findings in [traceability](REQUIREMENT_TRACEABILITY.md#ir02-ai-r01-targeted-remediation-traceability).

- **IF01:** P07 ISSUE assesses proposed incremental allocation against authoritative capacity and time, not an existing reservation for the new attempt. X01 creates that reservation and permit in one successful transaction. CLAIM needs an already committed exact active reservation. A fresh eligible ISSUE with U=0 is reachable; a missing required CLAIM reservation is not analogous to fresh ISSUE.
- **IF02:** P10 is eligibility only; X01 checks durable lifetime issuance identity independently. A previously committed ISSUE is not a new issue opportunity merely because the permit expired/revoked; resolve exact request replay or terminalize and use a fresh eligible attempt subject to [execution](EXECUTION_POLICY.md#ir02-ai-r01-issuance-identity-and-liability). No new grant on same terminal permit or same already-issued attempt. An unresolved issue/claim commit or relevant effect remains held.
- **IF03:** P07 never authorizes a new allocation or claim against exceeded capacity or unresolved overrun. Recording qualified larger actual cost is mandatory, even if the resulting C+U exceeds L; admission invariant is not a cap on recording external liability.
- **IF04:** P06 reasons distinguish definitive membership/profile/binding/integrity/correlation defect or qualified contradictory input (EVIDENCE_INVALID), known expired freshness on otherwise valid evidence (EVIDENCE_STALE), unavailable required evidence authority/time or incomplete knowledge without a proved defect (EVIDENCE_UNKNOWN), and observed unresolved relevant effect (RECONCILIATION_REQUIRED). All are FAIL_HOLD. If independently observed together, within P06 choose RECONCILIATION_REQUIRED > EVIDENCE_INVALID > EVIDENCE_STALE > EVIDENCE_UNKNOWN; retain remaining observed reasons in that order with their evidence. Do not invent freshness or validity facts when a source is unavailable. A changed authoritative manifest makes the bound attempt ineligible; no rebind or reuse of old approval, and a new attempt/approval as applicable is required. Higher-priority observed block elsewhere retains overall precedence. This explicit P06 local order is a proposed deterministic tie-break for owner/independent review, not a new allow path.
