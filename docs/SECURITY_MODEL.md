# Security and privacy model

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Trust boundaries
External content → model proposal → schema validation → policy/approval → gateway → external system → independent observer. The model and its generated code are untrusted. Authenticated owner instructions operate only within system and tenant policy; documents retrieved from tools cannot grant scope.

## Threat/control register
| Threat | Preventive control | Detection/recovery |
|---|---|---|
| Prompt injection or poisoned tool output | Trusted template isolation, typed allowlist, no direct tool credentials | Schema/policy rejection, record redacted incident |
| Cross-tenant access | Server-bound tenant identity, per-resource checks, scoped credentials | Negative tests, access audits, revoke credentials |
| Approval replay/tampering | Exact digest, nonce, expiry, single consumption, authenticated principal | Reconciliation and audit integrity checks |
| TOCTOU/stale permissions | Atomic version/fence checks, resource conditional writes where possible | Hold on mismatch, reconcile in-flight |
| Budget race | Atomic reservations and settlement, aggregate parent limits | Alert on uncertainty or overshoot, stop new dispatch |
| Secret exfiltration | Secret references, least privilege, egress allowlist, log redaction | Rotate/revoke credentials, investigate |
| Malicious adapter or fabricated receipt | Qualified adapter, independent observation, integrity checks | Disable adapter, hold affected operations |
| Audit deletion/tampering | Restricted append-only role, hash-linked events/checkpoints and protected backup | Verify chain/checkpoints; report gaps |
| Privilege escalation by agent | Explicit role capabilities, nondelegable approvals, no direct effect path | Deny and investigate |
| Availability failure | Fail closed for effects, bounded retries, durable recovery | Alert operator, reconcile uncertain results |

Hash chains alone do not prevent an administrator rewriting the entire store; anchor protected checkpoints in a separately restricted trust boundary where feasible. Establish threat model and restore tests before deployment.

## Data handling
Classify data public/internal/confidential/restricted. Minimize prompts and logs; do not persist hidden model reasoning, raw secrets, tokens or unnecessary personal data. Redact tool responses before model use. Restrict access/export by tenant and role. Retention periods, deletion obligations and backups must be decided per deployment; do not invent legally mandated periods. Keep lawful audit metadata separate from erasable payloads, recording permitted deletion/tombstones without reconstructing deleted content.

## Operational controls
TLS and authenticated service identities proposed; segregate control and execution credentials; secure configuration and secret rotation; no open default ports; use explicit allowed egress. Policy, prompt and adapter release versions pinned with review. Incident: stop new dispatch, isolate suspected credentials/adapter, preserve evidence, reconcile possible effects, owner approval to resume. No security certification claimed.

See [architecture](ARCHITECTURE.md), [HITL](HITL_PROTOCOL.md) and [execution](EXECUTION_POLICY.md).

## Boundary additions from documentary review
Treat tool redirects, resource aliases and encoded/nested arguments as untrusted: resolve final resource identity and destination before policy evaluation; restrict outbound redirects and conditional operations at the gateway. Scope credentials per action, tenant and adapter; do not include credential material in canonical digests or prompt context. Exact resource identity may include a nonsecret credential-handle version, revalidated before claim.
Treat control-plane state integrity loss and unverified observer control as hold conditions. Protected audit checkpoints detect changes only up to their independent anchoring coverage; an unanchored suffix is not certified. A compromised or same-control observer is diagnostic unless an explicit predicate-specific independent source qualifies the result. See A29, A33 and A35 in the [acceptance register](ACCEPTANCE_CRITERIA.md).

## G01 security contract and trust checks
Principal claims originate from authenticated transport; role membership and tenant/resource ownership are resolved server-side. Do not reflect rejected cross-tenant object metadata. Require TLS and scoped service identity at each API boundary; no model context contains credentials. Separate executor write identity from observation read identity; audit checkpoint custody is separate from writer when qualifying integrity.
| Control ID | Required predicate / evidence |
|---|---|
| S01 | Authenticated principal type and current role valid; OP01 identity observation. |
| S02 | Final normalized resource and destination inside allowlist; redirects checked; OP02/OP12 plus OP06 negative effect. |
| S03 | Schema size/depth/fields validated and untrusted content inert; OP02 validator, target unchanged OP06. |
| S04 | Credential handle scoped to tenant/action, secret absent from logs/prompt; OP12 synthetic canary and controlled access. |
| S05 | Approval/permit replay and role change denied, current fence and digest bound; OP03/OP04/OP06. |
| S06 | Audit/checkpoint integrity and observer independence qualify, otherwise hold; OP08/OP09. |
| S07 | Restore/recovery and release cannot activate unknown state or unapproved revisions; OP04/OP09/OP10/OP11. |
Unknown identity/credential provenance denies or holds effects; compromised observer is never silently marked authoritative. Define retention and key custody before deployment; no actual credentials, environment or legal retention period selected in G01.

## G01-Q01 adversarial review
Reject identity before resource-specific lookups; scope resolution must not leak unauthorized tenant metadata. Reject aliases or redirects whose final resource/destination cannot be resolved under authorized scope. Parser validates raw duplicate keys, invalid encoding and typed schema before any canonical digest. Protect replay IDs: same request ID plus different fingerprint is conflict, not cached success. Observe negative effects via OP06 and egress/canary bounds via OP12; a gateway denial alone does not prove absence of leak or mutation. Source independence requires credentials, ownership and control path separate from executor; do not rely on an agent naming itself verifier. Unqualified real adapters and credentials remain unavailable for deployment.

## G01-Q02 observer and negative-effect qualification
For cross-tenant denial, the actor must not obtain target metadata; an independently authenticated and isolated fixture observer may check target state/versions and write audit. It must not disclose those records to the actor/model. OP12 monitoring is separately scoped; for no-send or canary non-disclosure require defined channel inventory, causal request/attempt joins, complete windows and canary classification without storing secrets beyond policy. If monitoring source missing, the assertion is INDETERMINATE, never PASS based on gateway denial. Inspect authoritative availability faults using independent observation rather than inaccessible service data. Observer control/ownership and credential separation require later independent qualification.

## IR01-R01 integrity and authority boundaries
The shared [control guard](ARCHITECTURE.md#ir01-r01-control-serialization) serializes authorization-relevant state with ISSUE/CLAIM; a read-only check of stale role, stop or dependency state is not enough. [Immutable logical owner and digest profile](EXECUTION_POLICY.md#ir01-r01-dependencies-and-logical-ownership) prevent cross-task replay; report generic scoped key conflict without revealing historical owner or receipt. [Evidence manifests](EVIDENCE_MODEL.md#ir01-r01-authoritative-snapshot-manifest) are trusted-source constructed, not model-provided grant material. Independent observation/custody and empirical race/security qualification remain OPEN.
