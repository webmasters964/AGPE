# Product requirements document

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Product users and journeys
- Owner creates a task with allowed reads/writes, budgets and acceptance criteria; sees a plan, risks, evidence and the authority needed.
- Approver reviews a specific operation, side effects, expiry and rollback limitations; approves or rejects with identity recorded.
- Operator monitors progress, pauses execution and resolves uncertain receipts without repeating effects blindly.
- Reviewer traces decisions, evidence, policy revision and actual outcomes; can reject completion even after successful tool invocation.

## Functional requirements
| ID | Requirement |
|---|---|
| R01 | Authenticate principals; register tenant-scoped, versioned task scope and acceptance predicates. |
| R02 | Produce schema-validated proposals with observations, evidence, uncertainty, alternatives and bounded actions. |
| R03 | Evaluate active policy deterministically; deny unknown, conflicting or out-of-scope operations. |
| R04 | Obtain exact-operation, identity-bound, expiring approvals at required levels; support rejection and revocation. |
| R05 | Issue single-use permits; validate scope, digest, current policy, approval, budgets and fencing immediately before effects. |
| R06 | Reserve resources atomically, persist intent and receipts, reconcile uncertain outcomes without unsafe retries. |
| R07 | Verify authoritative observations against explicit predicates; withhold completion for missing or conflicting evidence. |
| R08 | Maintain correlated, access-controlled, append-only logical audit with integrity and sensitivity controls. |
| R09 | Provide task pause, cancellation, kill switch and recovery; never imply reversible effects are automatically undone. |
| R10 | Enforce least privilege, tenant isolation, data minimization, untrusted content handling and constrained tools. |
| R11 | Manage versioned prompts, model adapters and memory with provenance, expiry, review and rollback governance. |
| R12 | Permit learning proposals but prohibit automatic activation of policy, prompt or authorization changes. |
| R13 | Provide operator and approver views with accurate status, impact, outstanding approvals and unknown outcomes. |
| R14 | Validate contract compatibility and record acceptance results for each authorized release; keep documentary and runtime status distinct. |

## Nonfunctional requirements
| ID | Requirement / proposed criterion |
|---|---|
| N01 | Safety: no restricted effect in negative-path acceptance fixtures; fail closed on lost policy/approval state. |
| N02 | Availability: read-only degraded operation only when independently allowed; mutating work holds on loss of control-plane integrity. |
| N03 | Durability: acknowledged control decisions and intents survive restart; ambiguous external results enter reconciliation. |
| N04 | Privacy: no hidden model reasoning, secrets or unnecessary personal data in decision records; scoped access and retention. |
| N05 | Portability: model/tool adapters satisfy versioned contracts; no provider or Redis dependency in governance semantics. |
| N06 | Observability: correlate task, operation, attempt, approval, permit, receipt, evidence and policy versions. |
| N07 | Performance: report policy and gateway latency distributions and queue delay; no unmeasured SLA. |
| N08 | Cost control: enforce configured operation, token, spend and elapsed-time budgets; unknown cost exposure blocks bounded paid operations. |

## MVP priorities
P0: R01–R10, R13–R14, N01–N06, N08. P1: R11–R12 and N07; prompt version binding is P0 even if advanced memory/learning is deferred. First pilot is read-only plus reversible mutation against a disposable sandbox, not production or trading.

## UX states
Task status, decision status, execution outcome and verification result are separate fields. Never label an accepted request as successfully executed. Show waiting reasons, approval expiry, effect summary, evidence gaps and safe next action.

## Acceptance
[Acceptance criteria](ACCEPTANCE_CRITERIA.md) and [traceability](REQUIREMENT_TRACEABILITY.md) define initial fixtures and mappings. All runtime results remain NOT_RUN.
