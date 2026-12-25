# Security and privacy model

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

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
