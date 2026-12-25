# AI Governance Prompt Engine (AGPE)

> AGPE | IR01-R02 | v0.7-documentation | 2026-12-25 | Targeted documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Purpose
AGPE is a standalone, domain-neutral governance layer for autonomous AI work. It converts human objectives into bounded, evidence-backed operations, using structured decision summaries, tool use, critique and human oversight. It does not extract or store private model reasoning. The model proposes; deterministic controls authorize; an isolated executor acts; independent verification establishes outcomes.

## Foundation baseline
- Release candidate: IR01-R02 / v0.7-documentation; dated 2026-12-25.
- State: G00-01 and G00-02 published via merged PRs #1 and #2; G00-02 owner documentary acceptance recorded with limitations; G01 specification and Q01 remediation published via merged PRs #3 and #4; G01-Q02 published via PR #5; historical frozen G01 documentary closure with limitations recorded in Issue #6; IR01-R01 merged and documentary accepted with limitations; IR01-R02 targeted remediation candidate. Implementation, installation, deployment, live financial execution and runtime testing are not authorized.
- All design choices are proposed unless identified as a binding foundation constraint. No claim of formal compliance, security certification or runtime success is made. Owner separately authorized G01 specification only; implementation remains unauthorized.

## Operating principles
1. Deny by default. Unknown, stale or inconsistent authorization cannot permit effects.
2. Separate observation, proposal, decision, action and evidence. No model output constitutes authorization.
3. Bind approvals to exact canonical operations; distinguish scope amendment from approval.
4. Prefer read-only work; reserve irreversible operations for explicit human approval and additional safeguards.
5. Preserve uncertainty, protect sensitive data and make learning advisory.
6. Complete only against independently evaluated acceptance criteria.

## Navigation
| Area | Documentation |
|---|---|
| Project | [Charter](docs/PROJECT_CHARTER.md), [PRD](docs/PRD.md) |
| Design | [Architecture](docs/ARCHITECTURE.md), [Governance](docs/GOVERNANCE_MODEL.md), [Prompt engine](docs/PROMPT_ENGINE.md) |
| Control | [HITL](docs/HITL_PROTOCOL.md), [Agent contracts](docs/AGENT_CONTRACTS.md), [Execution](docs/EXECUTION_POLICY.md) |
| Assurance | [Evidence](docs/EVIDENCE_MODEL.md), [Security](docs/SECURITY_MODEL.md), [Memory](docs/MEMORY_MODEL.md) |
| Quality | [Acceptance](docs/ACCEPTANCE_CRITERIA.md), [Traceability](docs/REQUIREMENT_TRACEABILITY.md) |
| Delivery | [Roadmap](planning/DEVELOPMENT_ROADMAP.md), [Plan](planning/IMPLEMENTATION_PLAN.md), [Owner gates](planning/OWNER_AUTHORIZATION.md) |
| Agent instructions | [AGENTS.md](AGENTS.md) |

## Conceptual workflow
~~~mermaid
flowchart LR
 O[Owner objective] --> P[Planner and evidence]
 P --> G[Deterministic governance]
 G -->|Approval required| H[Human review]
 H --> G
 G -->|Permit| X[Execution gateway]
 G -->|Deny or hold| B[Blocked or waiting]
 X --> V[Verification]
 V --> A[Audit and learning proposal]
~~~

## Non-goals
No general-purpose model training, unattended unrestricted shell, trading strategy recommendations, broker integration, production deployment, or replacement of domain-specific legal and safety rules in G00. Integrations are future adapters, not dependencies of the foundation.

## G00-02 qualification summary
All 18 existing documents are reviewed against the merged G00-01 baseline; the Apache-2.0 license is outside remediation scope. The revised baseline preserves the 22 requirement IDs and expands scenario contracts from 23 to 36. The [qualification register](docs/ACCEPTANCE_CRITERIA.md#g00-02-qualification-register) records material findings and limitations. G00-02 owner documentary acceptance is recorded, including pending independent semantic acceptance, diagram rendering and runtime qualification. G01 adds atomic candidate assertions and contract specifications but does not qualify them. Owner must separately dispose of the G01 candidate.

## G01 contract navigation
| Contract | Design authority |
|---|---|
| Transport, records, concurrency and errors | [Architecture](docs/ARCHITECTURE.md#g01-service-and-record-contract) |
| Deterministic rules and reason precedence | [Governance](docs/GOVERNANCE_MODEL.md#g01-deterministic-rule-catalog) |
| Canonical serialization, digest vectors, permit and reservation | [Execution](docs/EXECUTION_POLICY.md#g01-canonical-operation-contract) |
| Approval aggregation and lifecycle predicates | [HITL](docs/HITL_PROTOCOL.md#g01-approval-record-and-predicates) |
| Authoritative observation channels | [Evidence](docs/EVIDENCE_MODEL.md#g01-observation-profiles) |
| Atomic fixture candidate assertions | [Acceptance](docs/ACCEPTANCE_CRITERIA.md#g01-atomic-candidate-register) |

G01-Q02 is documentation, not an implemented protocol or proof of runtime correctness. All installation, coding, live tools, deployments and G02+ remain blocked. Proposed protocol values are subject to owner review.

## G01-Q01 qualification navigation
The owner authorized consolidated semantic review and remediation of the existing 18 Markdown documents. All 108 original Axx.Pnn identities are retained as candidate assertions; composite variants are separated into leaf records in the [qualification register](docs/ACCEPTANCE_CRITERIA.md#g01-q01-assertion-qualification-register). Rule applicability and primary disposition are clarified in [governance](docs/GOVERNANCE_MODEL.md#g01-q01-rule-resolution), canonical raw-input and replay vectors in [execution](docs/EXECUTION_POLICY.md#g01-q01-canonical-vector-qualification), and observation admissibility in [evidence](docs/EVIDENCE_MODEL.md#g01-q01-profile-qualification). Author-assisted review is not independent acceptance. No runtime result or adapter capability is qualified. G02–G10 remain unauthorized.

## G01-Q02 final documentary disposition
PR #4 exact merged baseline verified. This contribution freezes the final proposed documentary register for owner disposition and independent review, not runtime or exhaustive semantic acceptance. Preserve all original 22 requirements, 36 scenarios, 108 candidate IDs, 150 prior leaf IDs and 12 observation profiles; review the [final fixture and evidence-binding register](docs/ACCEPTANCE_CRITERIA.md#g01-q02-final-evidence-binding-register), with [oracle roles and join contract](docs/EVIDENCE_MODEL.md#g01-q02-evidence-binding-contract). Additional positive-progress and negative-effect assertions close identified gaps; previous IDs retained. G02–G10 remain unauthorized. Do not repeat inventory-only cycles or start implementation; next gate is owner disposition and independent qualified review of the documented boundaries.

## IR01-R01 remediation candidate
The [frozen baseline](https://github.com/webmasters964/AGPE/commit/4e3e3e657c36bf775904d3f048bbccba745aee47) remains unchanged. [Issue #6](https://github.com/webmasters964/AGPE/issues/6) records historical G01 documentary closure. The [non-independent IR01-AI review](https://github.com/webmasters964/AGPE/issues/6#issuecomment-8057630915) returned 11 findings (10 material, one minor) for remediation. The owner authorized a single consolidated candidate within existing documents only; [finding-to-change and fixture traceability](docs/REQUIREMENT_TRACEABILITY.md#ir01-r01-remediation-traceability) identifies proposed corrective contracts and outstanding qualification. Candidate is not independent acceptance, owner acceptance or implementation authorization. G02–G10 NOT_AUTHORIZED; runtime NOT_RUN. Stop at PR, await owner review and explicit next authority.

## IR01-R02 targeted residual remediation
[PR #7](https://github.com/webmasters964/AGPE/pull/7) merged on revised immutable baseline 50febb33552254c2ae03713632a84af8c3d70a2a. Owner documentary acceptance remains historical; [Issue #6 author-assisted review](https://github.com/webmasters964/AGPE/issues/6#issuecomment-8058755687) found four residual groups. Owner authorized one targeted Markdown-only PR. [RF01–RF04 trace](docs/REQUIREMENT_TRACEABILITY.md#ir01-r02-targeted-remediation-traceability) addresses eight affected supplementary parent identities via 29 branch contracts, all proposed OPEN/NOT_RUN. The other 24 supplementary definitions remain unchanged. Independent review and owner disposition pending. G02–G10 NOT_AUTHORIZED; no software installation, implementation or further audit.
