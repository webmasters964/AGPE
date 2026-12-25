# Security and privacy model

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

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
