# Requirement traceability

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Baseline mapping
All requirement identities originate in the [PRD](PRD.md). Design references identify intended coverage, not proof of implementation. Cases refer to the [acceptance fixture register](ACCEPTANCE_CRITERIA.md). Every case is NOT_RUN; independent semantic acceptance is pending.

| ID | Design authority | Cases | Runtime |
|---|---|---|---|
| R01 | [Architecture](ARCHITECTURE.md), [governance](GOVERNANCE_MODEL.md) | A01 | NOT_RUN |
| R02 | [Prompt engine](PROMPT_ENGINE.md), [agents](AGENT_CONTRACTS.md) | A02 | NOT_RUN |
| R03 | [Governance](GOVERNANCE_MODEL.md) | A03 | NOT_RUN |
| R04 | [HITL](HITL_PROTOCOL.md) | A04,A20 | NOT_RUN |
| R05 | [Execution](EXECUTION_POLICY.md) | A05,A18 | NOT_RUN |
| R06 | [Execution](EXECUTION_POLICY.md), [architecture](ARCHITECTURE.md) | A06,A07,A19,A23 | NOT_RUN |
| R07 | [Evidence](EVIDENCE_MODEL.md) | A08,A19 | NOT_RUN |
| R08 | [Memory/audit](MEMORY_MODEL.md), [security](SECURITY_MODEL.md) | A09,A21 | NOT_RUN |
| R09 | [Execution](EXECUTION_POLICY.md), [HITL](HITL_PROTOCOL.md) | A10,A18 | NOT_RUN |
| R10 | [Security](SECURITY_MODEL.md), [agents](AGENT_CONTRACTS.md) | A11,A20,A22 | NOT_RUN |
| R11 | [Prompt engine](PROMPT_ENGINE.md), [memory](MEMORY_MODEL.md) | A12 | NOT_RUN |
| R12 | [Memory](MEMORY_MODEL.md), [owner gates](../planning/OWNER_AUTHORIZATION.md) | A13 | NOT_RUN |
| R13 | [PRD](PRD.md), [HITL](HITL_PROTOCOL.md) | A14 | NOT_RUN |
| R14 | [Acceptance](ACCEPTANCE_CRITERIA.md), [roadmap](../planning/DEVELOPMENT_ROADMAP.md) | A15 | NOT_RUN |
| N01 | [Governance](GOVERNANCE_MODEL.md), [execution](EXECUTION_POLICY.md) | A03,A05 | NOT_RUN |
| N02 | [Architecture](ARCHITECTURE.md) | A16 | NOT_RUN |
| N03 | [Execution](EXECUTION_POLICY.md), [memory](MEMORY_MODEL.md) | A07,A21 | NOT_RUN |
| N04 | [Security](SECURITY_MODEL.md), [memory](MEMORY_MODEL.md) | A11,A22 | NOT_RUN |
| N05 | [Architecture](ARCHITECTURE.md), [agents](AGENT_CONTRACTS.md) | A12 | NOT_RUN |
| N06 | [Architecture](ARCHITECTURE.md), [memory](MEMORY_MODEL.md) | A01,A09 | NOT_RUN |
| N07 | [PRD](PRD.md), [architecture](ARCHITECTURE.md) | A17 | NOT_RUN |
| N08 | [Execution](EXECUTION_POLICY.md), [agents](AGENT_CONTRACTS.md) | A06,A23 | NOT_RUN |

## Coverage accounting
22 requirement identities (14 functional + 8 nonfunctional); 23 scenario-level acceptance cases; each requirement has at least one mapped case. This is identity-level documentary coverage only, not exhaustive atomic coverage or certified semantics. No runtime execution, external adapter verification, quantitative performance baseline or independent acceptance.

## Change control
A requirement change must update its design owner, impacted acceptance predicates, evidence channels and trace row in one reviewed revision. Keep retired IDs with disposition rather than reusing them. Orphan requirements/cases block qualification. Future fixture granularity should bind each atomic requirement predicate to specific observation source, coverage and oracle independence, with exact fixture IDs.

See [owner gates](../planning/OWNER_AUTHORIZATION.md).
