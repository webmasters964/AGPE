# Human-in-the-loop authorization protocol

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Approval lifecycle
~~~mermaid
stateDiagram-v2
 [*] --> Pending
 Pending --> Approved: authenticated eligible principal
 Pending --> Rejected
 Pending --> Expired
 Approved --> Revoked
 Approved --> Expired
 Approved --> Consumed: bound single-use permit dispatch
~~~
A request is not a grant. Reviewers must see concrete resource, canonical parameters, intended effects, budget, evidence, risk, rollback limitations and exact expiry. Approval requires authenticated identity and role checked server-side. HOTL dashboards, notifications and silence cannot substitute for approval.

## Approval request and decision record
Required: approval_id, tenant_id, task_id, scope_revision, operation_id, operation_digest, policy_version, fence_epoch, risk_level, evidence_snapshot_digest, requested_at, expires_at, required_approver_roles, separation_of_duty_rule, budget_bounds, effect_summary, rollback_limits, challenge/nonce. Decision additionally records approver principal(s), authentication assurance, disposition, decided_at, reason, signature/integrity reference and revocation status. A principal cannot satisfy two distinct review roles by acting twice. Reject unauthorized or repeated decisions without altering authoritative state.

## Exact binding and revocation
Canonical operation digest includes resource identity/version, typed parameters, tool/action/version, scope, tenant, intended effect bounds and idempotency key. A changed operation, evidence snapshot when material, scope revision, policy revision, fence or expired approval requires re-evaluation and fresh approval as applicable. A grant is single-operation and single-dispatch; no time-window approval alone. Batch approval only if policy explicitly permits, every operation digest is enumerated, each has a distinct consumption record and bounded aggregate impact.

Revocation and dispatch compete through an atomic fence/consume check. If revocation wins, no dispatch. If dispatch already began, interrupt where supported, reconcile actual effects and report limitations; revocation does not undo a remote effect. Approval service failure holds protected actions.

## UI and escalation
- Show read-only evidence links, source/age, verified facts versus assumptions, material consequences, approval deadline and decision options.
- Approve, reject, request revision, or pause. Scope amendment is a separate signed revision, not an approve button.
- Timeout defaults to expired/held. Escalations notify designated role, do not silently grant fallback authority.
- High impact requests default to owner plus distinct reviewer; absence of qualified reviewer blocks L3 unless a separately authorized policy revision changes that requirement.
- Operator may stop execution; resumption requires revalidation and any required approvals. No agent may approve its own operation.

## Example
A proposed dependency install is L2. Owner reviews package identity, resolved version, source, manifest changes, cost and rollback. Approval applies to that exact digest; changing version after review invalidates it. In G00 the task scope disallows installation altogether, so approval cannot override that denial.

See [governance](GOVERNANCE_MODEL.md), [execution](EXECUTION_POLICY.md) and [owner gates](../planning/OWNER_AUTHORIZATION.md).
