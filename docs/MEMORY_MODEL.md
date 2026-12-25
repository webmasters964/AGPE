# Persistent context, audit and controlled learning

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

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

## Recovery and version discipline
A restored snapshot is not proof that no later effects occurred. Stop dispatch on recovery, compare database checkpoint and independent audit anchors, identify the post-backup observation gap and reconcile external intents, idempotency keys, actual effects and unsettled budgets before owner-approved resume. Revoke stale approval/permit grants by advancing the fence; preserve discrepancies rather than silently rewriting history. If the authoritative post-backup effect history cannot be reconstructed, retain a hold for affected resources.
Prompt/memory candidate, approved revision and active revision are separate identities. Pin active prompt/schema in invocation and reject stale outputs; migration of an in-flight task requires explicit scoped authorization and revalidation. Advisory memory can never supply current approval or substitute for authoritative evidence. See A33–A36 in the [acceptance register](ACCEPTANCE_CRITERIA.md).

## G01 audit and activation contract
Audit record version audit.v1: nonempty event_id, tenant_id, stream_id, sequence >= 0, previous_event_hash (null only at genesis), event_time_ms, recorded_at_ms, actor_id/role, task_id, operation_id/attempt_id where applicable, event_type, state_revision, policy/prompt/scope references, correlation_id, outcome, reason_codes, payload_ref, payload_digest, redaction_class. Integrity hash uses versioned canonical record excluding own hash; audit records may use schema-declared nullable fields distinct from operation profile. Bind payload digest to captured redacted bytes; exact hash algorithm SHA-256; anchored checkpoint contains stream_id, sequence, hash, independent custodian identity and time. No claim of tamper resistance for unanchored suffix.
Required event families TASK_SCOPE_CHANGED, PROPOSAL_VALIDATED, POLICY_DECIDED, APPROVAL_REVIEWED, PERMIT_ISSUED, CLAIM_COMMITTED, RECEIPT_RECORDED, EVIDENCE_APPENDED, PREDICATE_EVALUATED, FENCE_ADVANCED, BUDGET_SETTLED, RELEASE_ACTIVATED. Operation events correlate via attempt; do not invent missing event data on restore. Append state change and event/outbox atomically where they share transaction boundary; remote observations separately timestamped.
Activation predicate: candidate version exists, frozen evaluation baseline and required review records resolve, all applicable release conditions satisfied, owner authorization valid, expected active revision CAS passes. Otherwise active version unchanged. Migration of existing task requires revision amendment and revalidation; no mutation of historical approval. Audit/retention policy is a separately authorized deployment decision. Evidence profiles OP09/OP10 support these predicates.

## G01-Q01 integrity/replay clarification
Append-only logical audit records distinguish authoritative committed transitions from attempted writes and diagnostic agent reports. Duplicate event identity with same immutable digest returns existing record; mismatch is integrity conflict and hold, never overwrite. Checkpoint integrity proves linkage only across the anchored range; restore must identify unanchored suffix and unknown effect gaps. Reconciliation retains old and new evidence versions and unsettled exposure. Activation uses exact candidate/version and current active revision; governed activation is separate from task migration, which requires scope revision and revalidation. No learned association or persisted prompt can override current approval/permit state.

## G01-Q02 audit and registry evidence contract
An audit event must carry request correlation when operation/attempt IDs do not exist; issued IDs join later events, never fabricate them on denied proposals. Audit/registry observers compare pinned baseline version, active version and immutable candidate history; source_ref resolution and retention/expiry are separate checks (memory_id, source_ref/version, retention policy revision). A restore gap witness establishes the gap, not reconstructed truth; use independent checkpoints and actual external history before release. A missing authoritative audit segment or unavailable collector leaves integrity or effect predicates INDETERMINATE until reconciled. A qualification register is specification metadata, not an actual evidence ledger or runtime pass.

## IR01-R01 replay and restore boundary
Restore/replay preserves immutable logical key owners, exact guard generation high-water and dependency/verification/evidence revisions; unknown generation or potential late effects hold and reconcile. Follow [control serialization](ARCHITECTURE.md#ir01-r01-control-serialization) and [logical ownership](EXECUTION_POLICY.md#ir01-r01-dependencies-and-logical-ownership). Audit retains competing receipt and independent outcome evidence; stored summaries never replace authoritative manifest or cross-source truth. Restore tests and source qualification remain NOT_RUN.
