# Controlled execution policy

> AGPE | G01-Q02 | v0.5-documentation | 2026-12-25 | Final documentary candidate; runtime NOT_RUN

## Operation envelope
Required logical fields: tenant_id, task_id, scope_revision, operation_id, attempt_id, tool_id, adapter_version, action, a single canonical resource_id and expected resource_version (multi-resource effects decompose into explicit operations), typed parameters, intended effects, budget bounds, idempotency_key, dependencies, evidence snapshot digest, policy_version, fence_epoch, deadline. Validate raw values and reject ambiguous identifiers, apply versioned canonical serialization and collision-resistant digest (proposed SHA-256). Secret values are referenced by opaque handles, not included in audit. Canonicalization test vectors are a G01 deliverable.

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

Field groups: all IDs/version strings nonempty <=128 ASCII characters unless adapter permits bounded NFC resource identifiers; scope_revision/fence_epoch/deadline_ms nonnegative safe ints; evidence_snapshot_digest exactly 64 lowercase hex; parameters and effect_bounds objects validated by adapter; budget object {units,cost_minor,max_operations,currency,window_id} with nonnegative exact integers and known unit/currency; dependencies must arrive sorted unique operation IDs; unsorted/duplicate dependency arrays are rejected, not silently normalized. Deadline validity is strict server_now_ms < deadline_ms. Resource version must be authoritative and conditional check capability qualified where required. The example adapter schema below is synthetic only.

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

## G01-Q01 canonical vector qualification
Canonical profile remains AGPE-CANON-1. Top-level required key set is exact, no extensions; nested keys obey ASCII identifier grammar [A-Za-z][A-Za-z0-9_]* and adapter schema allowlists. Reject a BOM, invalid UTF-8, non-NFC string, duplicate keys at any depth (including equivalent escaped keys), C0/C1 controls and surrogate code points, floats/exponents/negative-zero raw tokens and unsafe integers. Legal JSON escape sequences may decode permitted NFC characters; normalize encoding to unescaped permitted Unicode except quote/backslash. No Unicode normalization repair. Schema validation follows parsing; reject unrecognized fields before computing a permit digest. Canonical serialization is only defined for schema-valid object. The single resource_id contract precludes implicit multi-target effects; batch is explicit operation list.
Logical idempotency index key = (tenant_id, tool_id, action, idempotency_key); bind immutable logical-effect digest separately to schema version, resolved resource_id, expected resource_version, adapter_version, canonical parameters and effect_bounds. Exclude attempt ID, deadlines, policy/fence, budget and evidence from logical-effect digest (these remain mandatory in full attempt digest). Those excluded fields may change only under fresh admission; changing logical-effect fields with same key yields KEY_COLLISION. For equivalent retries preserve same key+logical digest even when attempt/expiry changes. If expected remote resource version changes, it is a new logical effect and requires new key and authorization; never overwrite previous index. Record adapter capability and retention; unknown/expired external dedup is not permission to repeat.
## G01-Q01 budget and claim clarifications
Per-dimension U counts remaining uncovered outstanding reservation, not a settled amount twice. At settlement, atomically append immutable settlement ID, reduce U only by confirmed covered/released amount, increase C by confirmed actual exactly once. For partial effect keep unresolved balance; do not release more than outstanding. Unknown committed settlement is resolved by same ID before allocating; overrun liability still recorded and blocks new claims. Task deadline, approval and permit deadlines all enforced at claim; earliest is effective. Send without confirmed claim is forbidden. New stop before send blocks detectable unsent action; no local check proves remote cancellation after claim.

### Frozen raw-input variants and expected outcomes
Base bytes B = exact CV01 single-line JSON above, without newline. All transformations below are precise textual mutations of B (replace exact occurrence once; precondition that occurrence exists). No parser, policy evaluator or adapter implementation was run. Digest calculations are arithmetic over documentary JSON values.

| Vector | Exact raw transformation or setup | Expected outcome |
|---|---|---|
| CV01 | B unchanged | Canonical bytes B; digest `a05d98803a94cd12b6544a480ef88d68f8610051ca20403a724af5f9ccfa0f5f` |
| CV02 | Replace `"attempt_id":"a1"` with `"attempt_id":"a2"` | Canonical digest `654f09b0cd64c97361ffa02728bb508f2c199c5637d193815d12ec78f476e7e3`; same logical-effect digest |
| CV03 | Replace initial two key/value pairs `"action":"read","adapter_version":"1"` with `"adapter_version": "1", "action": "read"` | Legal raw key order/spacing; canonical bytes B; same digest |
| CV04 | Replace `"attempt_id":"a1"` with `"attempt_id":"a1","attempt_id":"a2"` | Reject duplicate key before digest; no permit |
| CV05a | Replace `"limit":1` with `"limit":1.0` | Reject raw float |
| CV05b | Replace `"limit":1` with `"limit":1e0` | Reject exponent token |
| CV05c | Replace `"limit":1` with `"limit":-0` | Reject negative-zero token before schema normalization |
| CV06a | Replace `"resource_id":"fixture:r1"` with `"resource_id":"fixture:e\u0301"` (literal JSON escape) | Decoded non-NFC string rejected, not normalized |
| CV06b | Replace final top-level closing brace with `,"unknown_field":1}` | Reject unknown field |
| CV07 | Replace `"resource_version":"v1"` with `"resource_version":"v2"` | Valid synthetic canonical digest `6d4ad326fb25f3b36459c7cb93e1bb9ce405ea73158ac0547e4dd4ae1fb93d42`, prior approval/permit invalid |
| CV08 | Register CV01 logical effect under id1, then submit CV07 as a fresh otherwise eligible candidate reusing id1 | KEY_COLLISION, distinct logical digest. No new claim |
| CV09 | B unchanged, server_now_ms = 1800000000000 | Deadline equality: P07 DEADLINE_EXPIRED, no permit/claim |
| CV10 | Replace `"dependencies":[]` with `"dependencies":["b","a"]` | Unsorted dependency array denied before digest |
| CV11 | Replace `"limit":1` with `"limit":9007199254740992` | Unsafe integer rejected |
| CV12 | Prepend UTF-8 BOM bytes EF BB BF to B | Reject raw bytes |
| CV13 | Replace `"attempt_id":"a1"` with `"attempt_id":"a1","attempt_\u0069d":"a2"` (literal escape) | Decode equivalent key, detect duplicate, reject |
| CV14 | Replace `"dependencies":[]` with `"dependencies":["a","a"]` | Duplicate dependency ID rejected |
| CV15 | Replace `"resource_id":"fixture:r1"` with `"resource_id":"fixture:\u00721"` (literal escape spelling r1) | Decodes to original permitted string; canonical bytes B; same digest |

Logical-effect projection fields are exactly schema_version, resource_id, resource_version, adapter_version, parameters, effect_bounds (tenant/tool/action/key are separately bound by index). Serialize using same canonical JSON profile. CV01/CV02 logical digest = `307784a0f4f06c8a1d2ce28e1b82ffd10ef919e738830d4d81cd17f62338aaee`; CV07 logical digest = `67fd0ade95b5d807fce618e3fb7ba8addfc8786fd5b19a57df65198aa40daeb6`. Thus CV02 requires new attempt approval where applicable but preserves logical key binding, while CV07 invalidates old approval and CV08 rejects key collision. Valid raw equivalents must produce the same full digest; invalid transformations have no valid canonical digest. CV01–CV09 original identities retained; CV05/CV06 variants named; CV10–CV15 add missing raw rejection/equivalence contracts. Cross-language serializer and actual policy execution remain NOT_RUN.

## G01-Q02 evidence and positive-progress qualification
In an otherwise eligible two-contender ISSUE/CLAIM fixture with same attempt, one available permit/reservation and no fault, require exactly one committed issuance/claim/consumption, not merely <=1 (zero progress would pass a pure safety upper bound). Separate safety-only fault fixtures may legitimately have zero. Admission holds are qualified by actual control decisions and complete gateway observation, not simulated receipts. No-send assertions need OP04 intent/claim history plus independent OP12 egress/dispatch monitoring across retry/recovery interval; provider key/receipt query OP07 corroborates only. No-effect assertions independently require qualified OP06 target state/audit and final visibility bound.
Define complete reservation window predicate per dimension C+U<=L at each durable atomic transition; for competing 1-unit requests with L=1,C=U=0 require one reservation admitted and no capacity overshoot. Settlement ID idempotency and actual overrun remain explicit. Positive eligible progress does not imply execution approval for real tools or project implementation.
CV01–CV15 and named variants are documentary inputs. CV03 has whitespace/key reorder and CV15 literal string escape equivalence; CV04/CV13 duplicate keys are invalid after decoding (never use a normal map parse to certify rejection). CV08 requires same logical-effect index and changed logical digest; CV09 holds at exact trusted deadline equality. Documented full and logical hashes are arithmetic values, not serializer release qualification.
