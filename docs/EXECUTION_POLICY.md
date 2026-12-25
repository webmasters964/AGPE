# Controlled execution policy

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

## Operation envelope
Required logical fields: tenant_id, task_id, scope_revision, operation_id, attempt_id, tool_id, adapter_version, action, resource IDs and expected resource version, typed parameters, intended effects, budget bounds, idempotency_key, dependencies, evidence snapshot digest, policy_version, fence_epoch, deadline. Normalize values, reject ambiguous identifiers, apply versioned canonical serialization and collision-resistant digest (proposed SHA-256). Secret values are referenced by opaque handles, not included in audit. Canonicalization test vectors are a G01 deliverable.

## Admission and dispatch
1. Authenticate caller, validate envelope, resolve authoritative resources and current versions.
2. Evaluate policy and risk; validate approval where applicable and evidence freshness.
3. Atomically reserve budget and issue expiring, single-use permit bound to exact operation and attempt digest and current fence/policy/scope revision. Persist permit ID, reservation and exact approval reference if needed; enforce no duplicate active claim/permit for the attempt.
4. At the dispatch claim, atomically reject stale/revoked/consumed permit, verify current policy/scope/local resource version, current approval/roles, expiry and fence, consume permit and required approval, and persist intent plus claim owner. Dispatch only from a confirmed durable intent using stable external idempotency key and conditional/fencing semantics as required. Recheck deadline, stop and fence at send; distinguish a local claim from remote application. If the claim transaction outcome is unknown, resolve it before sending. External resource versions must be enforced at the resource when needed; a local read is not sufficient.
5. Record receipt (KNOWN_SUCCESS, KNOWN_NO_EFFECT, UNCERTAIN, or PARTIAL_EFFECT), reservation settlement and audit. No success inferred from HTTP acknowledgement alone.
6. Trigger verification or reconciliation. Release unused reservation only when no effect or bounded settlement is established.

External systems are not within the database transaction. A distributed stop cannot guarantee cancellation after a dispatch claim or emitted request; local recheck narrows but cannot eliminate this remote race. Adapters for high-risk effects must demonstrate resource-side idempotency/conditional writes or an independently authoritative reconciliation path; otherwise deny.

## Permit fields
permit_id, operation_digest, attempt_id, tenant/task/scope, policy_version, fence_epoch, expiry, approval reference if needed, reservation_id, issued_at, state and consumption timestamp. Permit delivery must be protected and bound to gateway identity. Agent cannot reuse it as a bearer grant for another action. At most one authoritatively active dispatch per operation attempt; later attempts require fresh policy and authorization where required.

## Retry and reconciliation
| Observation | Permitted behavior |
|---|---|
| Proven unsent / known no effect | New attempt under fresh checks and permit; reuse external idempotency key if same logical effect |
| Known success | Verify outcome; do not repeat |
| Unknown / timeout / ambiguous receipt | Hold, query authoritative external state; no blind retry |
| Partial effect | Record actual committed portion; revalidate budget and propose separately authorized remediation |
| Contradictory observations | Hold and escalate; preserve both |

Recovery after crash inspects durable intent, adapter capability and external correlation; absence of record is not proof of no effect unless completeness is established. Compensation is a new operation with its own risk and approval, not automatic reversal.

## Kill switch
Tenant/task pause and global stop increment corresponding fence epoch and bar new issuance/dispatch; check authoritative state on every effect attempt. Revoke pending permits, cancel queued actions, signal in-flight adapters where supported. Preserve and reconcile possible effects, retain budget reservations until settled. Only authorized human can resume; resumption does not revive old permits. A claim accepted before a stop is in-flight until qualified proof establishes no effect or a resolved outcome.

## Capability restrictions
Allowlist tools, actions, resource scope and network destinations; deny arbitrary shell or unrestricted credentials by default. L3 only when adapter qualification, policy and exact owner authorization are present. G00 disallows all implementation and external mutations.

See [HITL](HITL_PROTOCOL.md), [evidence](EVIDENCE_MODEL.md), [security](SECURITY_MODEL.md).

## Identity, capacity and recovery invariants
- operation_id identifies logical effect; attempt_id identifies a particular authorized dispatch attempt. The logical external idempotency key is stable across equivalent retries, scoped to tenant/tool/resource and retained through reconciliation. Changed parameters or intended effect require a new logical operation/key; never reuse a key for different semantics.
- Canonical digest binds schema and digest version, tenant, task, scope revision, operation and attempt, tool/action/adapter version, exact resource identity/version, normalized parameters, effect bounds, budget, dependencies, evidence snapshot, policy, fence and deadline. Reject unknown or duplicate fields and ambiguous normalization. Exact vectors and schema are G01 deliverables.
- Reservation ledger tracks reserved, settled actual and unresolved exposure without double counting. Atomically enforce available = limit minus settled usage minus outstanding reservations, with units and budget window fixed. Actual settlement releases only unused known amount; if actual exceeds reserved bounds, retain liability, stop further claims and escalate. Unknown charge or rollback never frees capacity by assumption.
- Unknown database commit outcome: resolve deterministic permit/intent/claim identifiers against authoritative durability state; if uncertain remains, hold. Do not create another intent or send. Expired lease is not evidence of absence of effect.
- After dispatch, verification hold can re-evaluate evidence only; new remediation is a separately authorized operation. See A25–A28, A30–A32 and A36 in the [acceptance register](ACCEPTANCE_CRITERIA.md).
