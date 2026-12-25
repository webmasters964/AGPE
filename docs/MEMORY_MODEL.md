# Persistent context, audit and controlled learning

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Memory tiers
| Tier | Content | Authority |
|---|---|---|
| Working context | Current task scope, recent proposals and observations | Scope references resolve to authoritative store |
| Durable task records | Intent, receipts, approval, permit, state, predicates | Authoritative control-plane records under access checks |
| Knowledge memory | Retrieved summaries, patterns, lessons and source references | Advisory only; revalidate before use |
| Evaluation history | Frozen fixtures, metrics and candidate comparisons | Evidence for review, not an authorization grant |
| Audit ledger | Correlated decisions, lifecycle and change events | Logical append-only record; independently check integrity |

Each memory item has tenant_id, memory_id, type, source references, sensitivity, confidence/quality tag, created_at, updated_at/immutable version, expiry, supersession and allowed access. Never retrieve across tenant scope. Stale or conflicting items are marked explicitly; do not use them to silently widen credentials or reuse an old approval.

## Audit event
event_id, tenant, sequence/version, task/operation/attempt correlation, actor and role, event type, event time and recording time, active policy/prompt/scope versions, decision/approval/permit/receipt/evidence references, outcome/reason, redacted payload digest, preceding hash and checkpoint reference where configured. Append event and authoritative state transition atomically where possible. For remote receipts, record arrival and subsequent reconciliation as distinct events. Reconstruct timelines without collecting private chain-of-thought.

## Controlled learning lifecycle
~~~mermaid
flowchart LR
 E[Qualified evidence] --> C[Candidate improvement]
 C --> F[Frozen evaluation]
 F --> R[Human review]
 R -->|Authorize| A[Versioned activation]
 R -->|Reject| B[Archive with reason]
 A --> M[Monitor and rollback proposal]
~~~
Candidate includes affected prompts/rules, evidence, expected benefit, risk analysis, migration and rollback plan. Compare against pinned baseline using held-out and adversarial cases. Record regressions and uncertainty. Activation is a distinct authorized change, not a learned memory update; active tasks retain pinned prompts unless explicitly migrated and revalidated. Active policy change invalidates stale permits.

## Retention and recovery
Set owner-approved retention by data class during deployment qualification; daily/periodic backup frequencies and recovery targets require measurement. Protect backups, test restore and audit checkpoint verification, reconcile all intents before resuming after restoration. Delete expired advisory memory according to policy, retain only authorized audit metadata. Memory deletion does not revoke external effects; active approvals are resolved from current control state.

See [security](SECURITY_MODEL.md), [evidence](EVIDENCE_MODEL.md), [prompt engine](PROMPT_ENGINE.md).
