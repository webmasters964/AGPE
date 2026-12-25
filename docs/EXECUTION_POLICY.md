# Controlled execution policy

> AGPE | G01 | v0.3-documentation | 2026-12-25 | Contract specification candidate; runtime NOT_RUN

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
- Canonical digest binds schema and digest version, tenant, task, scope revision, operation and attempt, tool/action/adapter version, exact resource identity/version, normalized parameters, effect bounds, budget, dependencies, evidence snapshot, policy, fence and deadline. Reject unknown or duplicate fields and ambiguous normalization. The G01 canonical profile and documentary test vectors below specify the candidate protocol.
- Reservation ledger tracks reserved, settled actual and unresolved exposure without double counting. Atomically enforce available = limit minus settled usage minus outstanding reservations, with units and budget window fixed. Actual settlement releases only unused known amount; if actual exceeds reserved bounds, retain liability, stop further claims and escalate. Unknown charge or rollback never frees capacity by assumption.
- Unknown database commit outcome: resolve deterministic permit/intent/claim identifiers against authoritative durability state; if uncertain remains, hold. Do not create another intent or send. Expired lease is not evidence of absence of effect.
- After dispatch, verification hold can re-evaluate evidence only; new remediation is a separately authorized operation. See A25–A28, A30–A32 and A36 in the [acceptance register](ACCEPTANCE_CRITERIA.md).

## G01 canonical operation contract
Canonical profile AGPE-CANON-1; operation_digest = lowercase hex SHA-256 over UTF-8 bytes of canonical operation object, excluding the digest itself, authentication headers/secret material and derived decision/approval/permit IDs. Included required keys: schema_version, tenant_id, task_id, scope_revision, operation_id, attempt_id, tool_id, adapter_version, action, resource_id, resource_version, parameters, effect_bounds, budget, dependencies, evidence_snapshot_digest, policy_version, fence_epoch, deadline_ms, idempotency_key. Identity/resource strings use server-resolved canonical exact IDs, no aliases. Digest input is immutable for an attempt. Logical idempotency_key remains stable for equivalent effect retries; attempt changes digest. Resource/schema adapters enforce parameter and effect schemas; unknown keys rejected.
Serialization: JSON object, keys ASCII letters/digits/underscore, sort ascending by byte (ASCII) recursively; arrays retain declared order; unordered sets (dependencies) must be sorted unique before admission. Values only NFC strings (reject C0/C1 controls, surrogate code points), booleans, schema-permitted null, objects/arrays, exact safe integers in [-9007199254740991,9007199254740991]. Reject floats, exponent tokens, negative zero, duplicate keys, invalid UTF-8, leading zeros, unknown fields and non-NFC text. No insignificant whitespace, no BOM; non-ASCII remains UTF-8, escape only quote and backslash; integers shortest decimal, true/false/null lowercase. Validate raw tokens before normalization, so equivalent illegal input never silently passes. Primitive bounds and adapter schemas constrain object depth and length; proposed default max depth 16, max canonical payload 256 KiB.

Field groups: all IDs/version strings nonempty <=128 ASCII characters unless adapter permits bounded NFC resource identifiers; scope_revision/fence_epoch/deadline_ms nonnegative safe ints; evidence_snapshot_digest exactly 64 lowercase hex; parameters and effect_bounds objects validated by adapter; budget object {units,cost_minor,max_operations,currency,window_id} with nonnegative exact integers and known unit/currency; dependencies sorted unique operation IDs. Deadline validity is strict server_now_ms < deadline_ms. Resource version must be authoritative and conditional check capability qualified where required. The example adapter schema below is synthetic only.

## G01 permit, claim and reservation predicates
| Predicate | Pass condition |
|---|---|
| X01 | At issuance, P01–P08/P10 pass, no existing active permit/claim for attempt; atomically reserve all bounded budget components and persist permit. |
| X02 | Permit contains permit_id, digest/version, attempt_id, tenant/task/scope, policy/fence, expiry_ms, approval ID if required, reservation and state revision. |
| X03 | At claim, all current P01–P10 pass and strict server time before permit/approval/operation deadlines; transaction atomically consumes permit/required approval and persists claim+intent/outbox. |
| X04 | Unknown commit resolves same IDs via authoritative read; if inconclusive, no external send. Worker lease alone never proves unsent. |
| X05 | Send uses qualified adapter and stable idempotency key; enforce remote resource version/fence where required; stop detectable unsent work. Claim != send != application. |
| X06 | KNOWN_NO_EFFECT permits fresh attempt under re-evaluation only; KNOWN_SUCCESS verifies; PARTIAL_EFFECT and UNCERTAIN reconcile, no blind retry. |
| X07 | Reserve with atomically checked per-dimension available capacity; settle known actual and release only known unused; unknown retains full unresolved exposure. |
Budget per dimension/window: L = authorized capacity, C = cumulative known settled consumption, U = sum outstanding uncovered reservations (including unknown effects). Admission requires proposed r >= 0 and C+U+r <= L simultaneously in all dimensions. Atomic settlement reduces allocated U by confirmed settled/released amount and increments C by actual consumed amount exactly once, keyed by receipt settlement ID. If actual exceeds reservation, record liability C even if C+U > L, stop new claims and escalate; never cap observed actual to reservation.
Adapter classes: C0 authoritative read-only (no mutation); C1 reversible/conditional effect with qualified idempotency and observable completion; C2 material effect requiring precise remote conditional or fence support and authoritative query; C3 high/irreversible effect requiring explicitly approved risk, exact required capabilities and reconciliation oracle. Default deny L1–L3 when adapter cannot prove required capability; desktop or model based tool success is diagnostic, not adapter qualification. No actual adapter is qualified here.

## G01 documentary digest vectors
Synthetic read fixture parameter schema permits limit integer 1–10, effect_bounds.mutations = 0; budget currency INR and window w1 are fixture data, not production choices. CV01 input is the following exact single line (no trailing newline); expected sha256 = `a05d98803a94cd12b6544a480ef88d68f8610051ca20403a724af5f9ccfa0f5f`.

~~~json
{"action":"read","adapter_version":"1","attempt_id":"a1","budget":{"cost_minor":0,"currency":"INR","max_operations":1,"units":1,"window_id":"w1"},"deadline_ms":1800000000000,"dependencies":[],"effect_bounds":{"mutations":0},"evidence_snapshot_digest":"0000000000000000000000000000000000000000000000000000000000000000","fence_epoch":1,"idempotency_key":"id1","operation_id":"op1","parameters":{"limit":1},"policy_version":"p1","resource_id":"fixture:r1","resource_version":"v1","schema_version":"operation.v1","scope_revision":1,"task_id":"task1","tenant_id":"t1","tool_id":"synthetic"}
~~~

CV02 changes only attempt_id from a1 to a2, preserving logical idempotency_key id1; expected sha256 = `654f09b0cd64c97361ffa02728bb508f2c199c5637d193815d12ec78f476e7e3`. CV03 reorders object keys and adds legal insignificant whitespace at input; canonical output/digest equals CV01. CV04 duplicate attempt_id: reject before digest. CV05 limit 1.0, 1e0 or -0: reject raw token. CV06 non-NFC text or unknown field: reject. CV07 changed effect_bounds or resource version: digest differs, old approval/permit invalid; if outside synthetic schema reject. CV08 changed effect semantics while retaining idempotency_key: deny key collision, not dedup success. CV09 expiry equals server time: deny claim even with valid digest. Expected hashes calculated from documentary bytes, not a runtime serializer qualification. Cross-language reproduction and independent review pending.
