# Implementation planning (not authorized for execution)

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

## Proposed build order and packages
| Work package | Output | Dependencies / checks |
|---|---|---|
| WP01 | Contract schemas, canonicalization and rule catalog | G01 owner approval; freeze requirement mapping |
| WP02 | Scope, identity, policy store, deterministic evaluator | WP01; deny-by-default and stale revision tests |
| WP03 | Prompt registry and typed model adapters | WP01; injection, invalid schema, budget tests |
| WP04 | Approval service and web review UI | WP02; exact digest, replay, expiry, separation of duty |
| WP05 | Gateway, reservations, durable intent/outbox, adapters | WP02/WP04; concurrent consume, kill and uncertain receipt |
| WP06 | Observer/verifier and acceptance state | WP05; negative-effect and evidence completeness fixtures |
| WP07 | Audit, retrieval, backup and recovery | WP02/WP05/WP06; restore and tenant isolation |
| WP08 | Learning proposal registry and offline evaluation | WP03/WP06/WP07; activation denial |
| WP09 | Integrated verification and operational readiness | All applicable earlier packages; independent review |

## Proposed local pilot technology
Python/FastAPI control-plane, Angular web interface, self-hosted MongoDB replica set, bounded Python worker(s), model adapters for configured Ollama and permitted ChatGPT integration mechanisms. Select Strands or LangGraph after interface evaluation; both not required. Rust may independently qualify for an isolated gateway later. Pytest for contract/concurrency fixtures, Playwright for approval UI. No Redis, no mandatory paid dependency. Subscription access is not assumed equivalent to a callable API; verify supported usage and account limits before integration.

## Implementation discipline (future)
Implement in small authorized changes with requirements and acceptance IDs. Run contract tests before integration; test real adapter semantics separately from mocks. Use deterministic stubs for model tests, concurrency barriers and synthetic data. Review security and transaction failure paths. Persist results with exact baseline version and environmental prerequisites.

## Release and rollback proposal
Version policy, prompts, schemas and adapters independently; define migration compatibility and rollback before release. Rollback of code does not undo effects; reconcile intents before resume. Production deployment needs a signed owner authorization identifying environment, allowed resources, change window, recovery/restore evidence and incident contacts.

## Pending decisions before coding
Canonical serialization and test vectors; authentication/role model; MongoDB deployment durability; adapter interface and exact persistence transaction semantics; provider access constraints; operational budget and L3 reviewer availability; retention, backup and recovery targets; front-end screen acceptance; independent verification ownership. Resolve in G01 rather than silently assuming defaults.

See [roadmap](DEVELOPMENT_ROADMAP.md), [acceptance](../docs/ACCEPTANCE_CRITERIA.md).

## Contract work deferred to G01
Freeze identity and canonical digest vectors (including duplicate field, resource alias, attempt and idempotency cases), approval aggregation and expiry boundaries, permit issuance/claim linearization, external conditional/fencing capability tiers, reservation accounting and ambiguous transaction recovery. Specify per-predicate authority, independence, correlation, horizon and completeness. Expand all scenario-level fixtures into atomic cases with explicit applicability and verdict rules. No installation or coding is authorized by this list.
An adapter capability matrix must identify which remote effects are conditional, idempotent, observable, reversible or unsupported, and which risk classes are denied. Do not qualify mock behavior as a real adapter guarantee. Any proposed provider access, environment choice or dependency needs later owner authorization and qualification.
