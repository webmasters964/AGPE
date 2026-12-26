# Implementation planning (not authorized for execution)

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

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

## Contract work specified in G01
Freeze identity and canonical digest vectors (including duplicate field, resource alias, attempt and idempotency cases), approval aggregation and expiry boundaries, permit issuance/claim linearization, external conditional/fencing capability tiers, reservation accounting and ambiguous transaction recovery. Specify per-predicate authority, independence, correlation, horizon and completeness. Expand all scenario-level fixtures into atomic cases with explicit applicability and verdict rules. G01 provides documentary candidate contracts in the existing files; no installation or coding is authorized by this list.
An adapter capability matrix must identify which remote effects are conditional, idempotent, observable, reversible or unsupported, and which risk classes are denied. Do not qualify mock behavior as a real adapter guarantee. Any proposed provider access, environment choice or dependency needs later owner authorization and qualification.

## G01 specification handoff
| Design packet | Canonical destination | Later implementation gate |
|---|---|---|
| Service/record ownership, revision and retry rules | [Architecture](../docs/ARCHITECTURE.md#g01-service-and-record-contract) | G02+ |
| P01–P10 admission precedence | [Governance](../docs/GOVERNANCE_MODEL.md#g01-deterministic-rule-catalog) | G02 |
| Proposal schema and role capabilities | [Prompt](../docs/PROMPT_ENGINE.md), [agents](../docs/AGENT_CONTRACTS.md) | G03 |
| H01–H06 approval conditions | [HITL](../docs/HITL_PROTOCOL.md#g01-approval-record-and-predicates) | G04 |
| Canonical vectors and X01–X07 | [Execution](../docs/EXECUTION_POLICY.md#g01-canonical-operation-contract) | G05 |
| OP01–OP12 and atomic candidate predicates | [Evidence](../docs/EVIDENCE_MODEL.md#g01-observation-profiles), [acceptance](../docs/ACCEPTANCE_CRITERIA.md#g01-atomic-candidate-register) | G06/G09 |
| Security and audit/activation contracts | [Security](../docs/SECURITY_MODEL.md), [memory](../docs/MEMORY_MODEL.md) | G07/G08 |

G01 candidate is not an implementation backlog authorization. Resolve exact transport/API choices, database indexes/transactions, role identity integration, adapter schemas/horizons, workload baseline and independent review before claiming readiness. Preserve owner stage boundary in every future PR.

## G01-Q01 handoff obligations
Before future implementation, independently inspect rule-resolution dependency graph, raw-token rejection, canonical vector outputs, logical-effect key collision rules, approval aggregation and terminal states, transaction replay/unknown outcome, per-window reservation accounting and source qualification. Resolve endpoint-specific schemas, exact profiling windows, time authority, role custody and external idempotency retention. The current 108 candidate IDs and leaf predicates are documentary inputs to a future harness; no harness installation or code execution authorized. Record cross-language conformance and true atomic fixture coverage as pending, not passed.

## G01-Q02 independent review packet
Review the explicit leaf/profile binding roles, expected-progress cases, denied pre-admission causal joins, outage/gap witnesses, exact profile selectors/windows, negative send/effect distinction, typed reason vocabulary, raw canonical vector transformations and exact stage record. Independently decide whether unresolved endpoint-specific facts require hold or later scoped validation; no adapter or fixture implementation during G01-Q02. Freeze accepted documentary baseline only after owner disposition. Future implementation must establish exact physical schemas, source field paths/joins, collector identities, visibility windows, source completeness and cross-language conformance under separate authority. No repeated inventory audit substitutes for this review.

## IR01-R01 handoff boundaries
The candidate [traceability](../docs/REQUIREMENT_TRACEABILITY.md#ir01-r01-remediation-traceability) specifies required future proof obligations: phase-correct ledger, guard-write serialization and generation, dependency graph, authoritative manifest, paired outcome oracles/gap witnesses, digest-profile interop, immutable logical owner. No code, install or test execution now. Follow the [three separate exit checkpoints](DEVELOPMENT_ROADMAP.md#ir01-r01-documentary-versus-empirical-exit); concrete implementation/empirical qualification requires separately scoped authorization. Preserve G02–G10 not authorized; independent acceptance pending.

## IR03-P02 restricted G02 pilot proposal interface (inert)

The [owner pathway proposal](OWNER_AUTHORIZATION.md#ir03-p02-proposed-conditional-owner-led-g02-pilot-pathway) proposes a later, finite, isolated evaluator-only pilot following separate documentary amendment disposition, bounded OR01 deferral activation and explicit work order. It does not authorize a pilot, alter G02-P01 normative contracts, select/install dependencies, run tests, perform repository effects or release any stage. G02-P01 external reconciled plan remains planning only; future work order must rebind the exact approved amended baseline. The current eight planned work packages are not all authorized implementation.

| G02 package | Proposed pilot portion only if later explicitly authorized | Excluded / later gate |
|---|---|---|
| G02-01 | Pure scoped identity/scope decision checks on synthetic identity and resource facts | Actual auth service, real tenant access, credential storage |
| G02-02 | Deterministic P01–P10 decision/skip/reason vectors, including P06 IF04 | Runtime policy service, grants or execution |
| G02-03 | Deterministic risk attributes and deny/hold classification from synthetic context | Actual adapter capability/provider qualification |
| G02-04 | Canonical schema/profile validation and immutable input binding using pinned CV01–CV19 | Actual registry, activation, durable fencing/CAS/replay |
| G02-05 | P04 dependency and P07 budget eligibility with controlled facts, IF01/IF03 phase semantics | Actual ledger, transactions, reservations and settlement |
| G02-06 | P08/P09 eligibility and exact synthetic terminal/unknown facts; IF02 lifetime issue contract boundary | Approval UI/service, permit/grant issuance, actual claim/intent or outbox |
| G02-07 | Prebound evaluator-only/negative test mappings, exact expected vectors, results and limitations | Test execution now; real OP04-H history, OP05 settlement, OP06/OP07 observation, independent evidence, full integrated fixture PASS |
| G02-08 | B/C authorizations, bounded task envelope, evidence handoff and stop | Full G02 acceptance, new gates, deployment or next task without separate authorization |

No real issuance/claim/transaction is in pilot scope even if test vector contains these labels. Candidate outputs would remain isolated and non-independent. Freeze expected outcomes before any future authorized execution; failed/incomplete evidence stops, no auto-repair or scope expansion. Independent acceptance plus separate owner disposition required before full G02 acceptance or G03–G10 progression. Mandatory later empirical/operational prerequisites unchanged. No implementation/test activity is authorized by IR03-P02.
