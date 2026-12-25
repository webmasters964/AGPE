# Human-in-the-loop authorization protocol

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

## Approval lifecycle
~~~mermaid
stateDiagram-v2
 [*] --> Pending
 Pending --> Approved: all required eligible principals
 Pending --> Rejected
 Pending --> Expired
 Approved --> Revoked
 Approved --> Expired
 Approved --> Consumed: atomic dispatch claim
~~~
A request is not a grant. Reviewers must see concrete resource, canonical parameters, intended effects, budget, evidence, risk, rollback limitations and exact expiry. Approval requires authenticated identity and role checked server-side. HOTL dashboards, notifications and silence cannot substitute for approval.

## Approval request and decision record
Required: approval_id, tenant_id, task_id, scope_revision, operation_id, operation_digest, policy_version, fence_epoch, risk_level, evidence_snapshot_digest, requested_at, expires_at, required_approver_roles, separation_of_duty_rule, budget_bounds, effect_summary, rollback_limits, challenge/nonce. Decision additionally records approver principal(s), authentication assurance, disposition, decided_at, reason, signature/integrity reference and revocation status. A principal cannot satisfy two distinct review roles by acting twice. Reject unauthorized or repeated decisions without altering authoritative state.

## Exact binding and revocation
Canonical operation digest includes resource identity/version, typed parameters, tool/action/version, scope, tenant, intended effect bounds and idempotency key. A changed operation, evidence snapshot when material, scope revision, policy revision, fence or expired approval requires re-evaluation and fresh approval as applicable. A grant is single-operation, single-attempt and single-dispatch-claim; no time-window approval alone. Include attempt_id and approval decision version in binding, and consume exact grant and permit together at dispatch claim. An expired unused permit may be re-issued only after current approval and scope checks; once a grant is consumed a retry requires a fresh grant when approval is required. Batch approval only if policy explicitly permits, every operation digest is enumerated, each has a distinct consumption record and bounded aggregate impact.

Revocation and dispatch compete through an atomic fence/consume check. If revocation wins before atomic dispatch claim, no new claim is possible. If claim wins, the effect may already be in flight; stop an unsent operation where detectable, interrupt where supported, reconcile actual effects and report limitations. Revocation does not undo a remote effect. Approval service failure holds protected actions.

## UI and escalation
- Show read-only evidence links, source/age, verified facts versus assumptions, material consequences, approval deadline and decision options.
- Approve, reject, request revision, or pause. Scope amendment is a separate signed revision, not an approve button.
- Timeout defaults to expired/held. Escalations notify designated role, do not silently grant fallback authority.
- High impact requests default to owner plus distinct reviewer; absence of qualified reviewer blocks L3 unless a separately authorized policy revision changes that requirement.
- Operator may stop execution; resumption requires revalidation and any required approvals. No agent may approve its own operation.

## Example
A proposed dependency install is L2. Owner reviews package identity, resolved version, source, manifest changes, cost and rollback. Approval applies to that exact digest; changing version after review invalidates it. In G00 the task scope disallows installation altogether, so approval cannot override that denial.

See [governance](GOVERNANCE_MODEL.md), [execution](EXECUTION_POLICY.md) and [owner gates](../planning/OWNER_AUTHORIZATION.md).

## Reviewer aggregation and time
Until every required distinct authenticated reviewer approves the same immutable approval request/digest, state remains Pending. Record each reviewer disposition separately with identity, role, decision version and timestamp; any required rejection terminates that request, rather than treating another reviewer's approval as an override. Eligibility and separation of duties are revalidated at claim, so revoked roles or superseded policy invalidate unused grants.
Use trusted server time and strict deadline predicate current_time < expires_at; equality is expired, not valid. Untrusted client clocks never determine authority. A timed-out approval write is resolved by approval_id and decision version before retry. HOTL observe/pause and project stage authorization do not substitute for the required operation grant. See A25–A27 and A30 in the [acceptance register](ACCEPTANCE_CRITERIA.md).
