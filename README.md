# AI Governance Prompt Engine (AGPE)

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

## Purpose
AGPE is a standalone, domain-neutral governance layer for autonomous AI work. It converts human objectives into bounded, evidence-backed operations, using structured decision summaries, tool use, critique and human oversight. It does not extract or store private model reasoning. The model proposes; deterministic controls authorize; an isolated executor acts; independent verification establishes outcomes.

## Foundation baseline
- Release: G00-02 / v0.2-documentation; dated 2026-12-25.
- State: G00-01 foundation published via merged PR #1; G00-02 documentary remediation candidate for owner review. Implementation, installation, deployment, live financial execution and runtime testing are not authorized.
- All design choices are proposed unless identified as a binding foundation constraint. No claim of formal compliance, security certification or runtime success is made. G00-02 review does not authorize G01 or any implementation.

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
All 18 existing documents are reviewed against the merged G00-01 baseline; the Apache-2.0 license is outside remediation scope. The revised baseline preserves the 22 requirement IDs and expands scenario contracts from 23 to 36. The [qualification register](docs/ACCEPTANCE_CRITERIA.md#g00-02-qualification-register) records material findings and limitations. G00-02 authorizes documentation and its GitHub contribution only. Independent semantic acceptance, diagram rendering, atomic fixture expansion and runtime acceptance remain pending. The owner must explicitly dispose of the candidate.
