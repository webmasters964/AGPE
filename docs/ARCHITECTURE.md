# System architecture

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Boundaries and trust
~~~mermaid
flowchart TB
 U[Owner and operator UI] --> T[Task control API]
 T --> Q[Durable task coordinator]
 Q --> M[Model adapters and agents]
 M --> P[Proposal validator]
 P --> G[Policy and authorization]
 U --> H[Approval service]
 H --> G
 G --> X[Execution gateway]
 X --> D[Scoped tool adapters]
 D --> E[External systems]
 E --> V[Authoritative observers]
 V --> W[Verifier]
 Q --> S[(Durable state)]
 G --> S
 H --> S
 X --> S
 W --> S
 S --> A[Audit projection]
~~~
Agents have no direct effect credentials; model responses and external content are untrusted. The gateway is a separate trust boundary with adapter-specific credentials. The UI cannot mint permits or treat client-supplied roles as authenticated facts.

## Logical components
| Component | Owns | Must not own |
|---|---|---|
| Task coordinator | Task state, scope revision, budgets, orchestration | Independent approval issuance |
| Prompt registry/model adapter | Versioned templates, structured response validation, model provenance | Authorization decisions |
| Policy engine | Evaluation of versioned rules and input snapshot | External effects |
| Approval service | Authenticated approvals, revocation, review record | Tool credentials |
| Execution gateway | Permit lifecycle, intent/receipt, adapter dispatch | Model-generated permission |
| Evidence/verifier | Observations, predicates, verification decision | Retroactive scope changes |
| Audit and memory | Correlated immutable logical events and derived retrieval | Being sole authority for current permissions |
| UI | Task/approval/incident projections | Enforcement |

## Storage and transaction boundary
Proposed implementation: self-hosted MongoDB with a transaction-capable replica set, using unique tenant-scoped operation and idempotency keys. One atomic transaction reserves budget, records intent, consumes a valid permit and checks current fence/policy revision, with majority durability appropriate to deployment. External side effects are outside that transaction: adapter fencing/idempotency or reconciliation is required; no universal exactly-once guarantee. Durable outbox records help dispatch/recover. Critical permission checks are authoritative reads, not cached projections.

Conceptual collections: tasks, scopes, policy_versions, prompts, approvals, permits, operation_intents, receipts, budget_reservations, evidence, verification_results, audit_events, outbox, memory_items. Each includes tenant, schema version and timestamps; enforce ownership and unique constraints.

## Protocol contracts
Identifiers: task_id, scope_revision, operation_id, attempt_id, approval_id, permit_id, policy_version, prompt_version, fence_epoch, evidence_id. Operation envelope and lifecycle in [execution](EXECUTION_POLICY.md); approval and decision semantics in [HITL](HITL_PROTOCOL.md) and [governance](GOVERNANCE_MODEL.md). For inter-service APIs, define authenticated principal, typed schema, idempotency key and correlation ID at G01; unauthorized requests have no effect. Transport choice does not change policy meaning.

## Initial deployment proposal
Single self-hosted modular backend with isolated gateway process, MongoDB, browser UI; scalable worker services only after contract qualification. FastAPI/Python is a pragmatic initial option for agent orchestration, Angular for web UI, Strands/LangGraph as interchangeable candidates, Ollama/ChatGPT or other explicitly authorized model adapters. Rust gateway is an alternative for later evaluation, not a mandated second stack. No Redis. Use durable database queue/outbox and bounded workers. No dependencies are installed or selected irrevocably.

## Failure modes
| Failure | Handling |
|---|---|
| Model unavailable or invalid schema | Bounded retry for proposal only; hold task, no permit |
| Policy store unavailable | Deny effects; hold, alert |
| Crash before external dispatch | Inspect durable intent; dispatch only if valid and proven unsent |
| Crash after possible dispatch | UNCERTAIN; reconcile via authoritative adapter query before retry |
| Kill switch | Increment fence, revoke pending permits; prevent new dispatch, reconcile in-flight effects |
| Observer unavailable | Verification INDETERMINATE; no completion |

See [security](SECURITY_MODEL.md), [memory](MEMORY_MODEL.md) and [acceptance](ACCEPTANCE_CRITERIA.md).
