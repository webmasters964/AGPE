# Human-in-the-loop authorization protocol

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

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
Canonical operation digest includes resource identity/version, typed parameters, tool/action/version, scope, tenant, intended effect bounds and idempotency key. A changed operation, exact evidence snapshot, scope revision, policy revision, fence or expired approval requires re-evaluation and fresh approval as applicable. A grant is single-operation, single-attempt and single-dispatch-claim; no time-window approval alone. Include attempt_id and approval decision version in binding, and consume exact grant and permit together at dispatch claim. An expired unused permit is terminal for its attempt; no replacement using that attempt or grant. After qualified resolution of prior issuance/claim/send/effect and settlement, a separately eligible retry uses a fresh attempt/digest, current scope and fresh exact approval where required, with a new permit and reservation. A consumed grant never becomes reusable. See the IR02-AI-R01 issuance identity contract in execution policy. Batch approval only if policy explicitly permits, every operation digest is enumerated, each has a distinct consumption record and bounded aggregate impact.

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

## G01 approval record and predicates
Immutable request fields: tenant_id, task_id, scope_revision, operation_id, attempt_id, digest_version, operation_digest, policy_version, fence_epoch, evidence_snapshot_digest, risk_level, required_role_set, distinct_reviewers_required, budget, requested_at_ms, expires_at_ms, nonce, approval_id. Request state version is separate monotonic integer. Validity requires requested_at_ms <= server_now_ms < expires_at_ms; exactly expiry is invalid. Reviewer events include reviewer principal, verified role and role revision, decision APPROVE/REJECT, nonce/request digest, event time and expected state version; no reviewer can fill two required distinct roles.
| Predicate | Pass condition |
|---|---|
| H01 | Request digest matches current attempt and all bound fields; no partial approvals across revisions. |
| H02 | Current eligible role set fully covered by distinct authenticated principals; no conflicting rejection. |
| H03 | Server time strictly before expiry; approval status Approved and not consumed/revoked. |
| H04 | Current scope, exact evidence digest, policy, fence and reviewer role revisions equal reviewed bindings; any changed binding requires a fresh request under v1. |
| H05 | At claim, atomic state revision matches and grant transitions Approved -> Consumed with same intent/permit ID. |
| H06 | Revocation before claim commits -> no claim; claim before revocation -> affected intent reconciled. |
Initial request Pending. Reviewer append and state aggregation commit atomically; rejected/expired/revoked/consumed requests are terminal for new claims. On request amendment generate a new approval ID; retain old disposition. L3 defaults to owner plus distinct eligible reviewer. No reviewer fallback without authorized policy change. Exact approval use on each attempt; grant consumed even if later proven unsent, fresh approval required for next applicable claim. Owner/documentary stage authorization is never H02 evidence.

## G01-Q01 approval eligibility
Treat required_role_set as an ordered canonical list of role slots, each with a distinct required principal when separation applies (L3 default owner and independent reviewer). One review event fills at most one slot; a principal with two roles cannot fulfill both distinct slots. Each approval event binds approval_id, request_digest, reviewer_id, role_id, role_revision, disposition and expected request state version. Request_digest uses a separately versioned homogeneous request schema over immutable fields; no circular reference to event hashes or current state. Exact schema bytes remain a separately qualified contract before implementation.
A reviewer rejection, expiration, revocation or consumption is terminal for new claims. A lost response is resolved by request ID and review event ID; duplicate exact event may return existing result but cannot append another approval. A changed event payload with same ID is conflict. Role revocation, changed role revision, stale evidence digest, policy/scope/fence change, or expiry invalidates unused grant at claim; no "materiality" exception in v1. Use trusted strict time boundaries; future-request timestamps invalid if server time precedes request. Approval revocation before claim prevents claim; after claim only stop/reconcile, not guaranteed remote cancellation.

## G01-Q02 approval observation discipline
Approval request/decision events bind review/role revision, request digest, attempt and claim identifiers. When approval store is unavailable, independent OP12 fault witness records interval/request and OP03 is a gap/baseline witness, not a fabricated current approval. OP04 committed claim store must show zero new claims through interval and recovery; if claim source unavailable, fixture itself INDETERMINATE. Distinct reviewers must fill separate slots, with exact digest, role revisions and strict time. A positive fully approved synthetic fixture must show one eligible committed claim when all other prerequisites pass and fault-free dispatch setup is stipulated; that check is not proof of actual remote application. Consumed/revoked/expired grants remain terminal for next claim.

## IR01-R01 authoritative approval evidence
**F02/F09.** Approval request uses immutable operation.v1 / AGPE-CANON-1 mapping and exact attempt digest. Reviewers receive the authoritative manifest identity, digest and policy-permitted evidence projection computed by trusted control plane, not a caller-proposed checksum; bind the exact reviewed manifest and all H predicates. H01 rejects unknown/mismatched digest_version even when hash text matches. H04 requires recomputation of current [snapshot manifest](EVIDENCE_MODEL.md#ir01-r01-authoritative-snapshot-manifest), member/version equality, valid freshness, correlation, integrity and contradiction disposition at ISSUE and CLAIM. Changed manifest -> new immutable attempt and fresh request/grant where required; missing/stale/unqualified proof -> hold even if same digest. Reviewers cannot replace omitted members or waive P06 with approval. Manifest digest is separate from the approval request digest, which excludes derived events/state and remains a pending separately qualified byte-schema contract. Role/approval revocation participates in shared control guard; a consumed or expired grant/permit cannot be repaired by fresh approval on the same invalid permit. No new approval semantics authorize implementation.
