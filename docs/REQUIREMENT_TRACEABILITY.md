# Requirement traceability

> AGPE | G00-02 | v0.2-documentation | 2026-12-25 | Remediated candidate; runtime NOT_RUN

## Baseline mapping
All requirement identities originate in the [PRD](PRD.md). Design references identify intended coverage, not proof of implementation. Cases refer to the [acceptance fixture register](ACCEPTANCE_CRITERIA.md). Every case is NOT_RUN; independent semantic acceptance is pending.

| ID | Design authority | Cases | Runtime |
|---|---|---|---|
| R01 | [Architecture](ARCHITECTURE.md), [governance](GOVERNANCE_MODEL.md) | A01,A24 | NOT_RUN |
| R02 | [Prompt engine](PROMPT_ENGINE.md), [agents](AGENT_CONTRACTS.md) | A02,A24,A29,A34 | NOT_RUN |
| R03 | [Governance](GOVERNANCE_MODEL.md) | A03,A24 | NOT_RUN |
| R04 | [HITL](HITL_PROTOCOL.md) | A04,A20,A25,A26,A27,A30 | NOT_RUN |
| R05 | [Execution](EXECUTION_POLICY.md) | A05,A18,A25,A26,A27,A28,A30,A36 | NOT_RUN |
| R06 | [Execution](EXECUTION_POLICY.md), [architecture](ARCHITECTURE.md) | A06,A07,A19,A23,A27,A28,A30,A31,A33,A36 | NOT_RUN |
| R07 | [Evidence](EVIDENCE_MODEL.md) | A08,A19,A32,A35 | NOT_RUN |
| R08 | [Memory/audit](MEMORY_MODEL.md), [security](SECURITY_MODEL.md) | A09,A21,A33,A35 | NOT_RUN |
| R09 | [Execution](EXECUTION_POLICY.md), [HITL](HITL_PROTOCOL.md) | A10,A18,A26,A28,A32,A33 | NOT_RUN |
| R10 | [Security](SECURITY_MODEL.md), [agents](AGENT_CONTRACTS.md) | A11,A20,A22,A24,A29,A35 | NOT_RUN |
| R11 | [Prompt engine](PROMPT_ENGINE.md), [memory](MEMORY_MODEL.md) | A12,A34 | NOT_RUN |
| R12 | [Memory](MEMORY_MODEL.md), [owner gates](../planning/OWNER_AUTHORIZATION.md) | A13,A34 | NOT_RUN |
| R13 | [PRD](PRD.md), [HITL](HITL_PROTOCOL.md) | A14,A32 | NOT_RUN |
| R14 | [Acceptance](ACCEPTANCE_CRITERIA.md), [roadmap](../planning/DEVELOPMENT_ROADMAP.md) | A15,A36 | NOT_RUN |
| N01 | [Governance](GOVERNANCE_MODEL.md), [execution](EXECUTION_POLICY.md) | A03,A05,A28,A36 | NOT_RUN |
| N02 | [Architecture](ARCHITECTURE.md) | A16 | NOT_RUN |
| N03 | [Execution](EXECUTION_POLICY.md), [memory](MEMORY_MODEL.md) | A07,A21,A27,A33 | NOT_RUN |
| N04 | [Security](SECURITY_MODEL.md), [memory](MEMORY_MODEL.md) | A11,A22,A29,A35 | NOT_RUN |
| N05 | [Architecture](ARCHITECTURE.md), [agents](AGENT_CONTRACTS.md) | A12,A34 | NOT_RUN |
| N06 | [Architecture](ARCHITECTURE.md), [memory](MEMORY_MODEL.md) | A01,A09,A33 | NOT_RUN |
| N07 | [PRD](PRD.md), [architecture](ARCHITECTURE.md) | A17 | NOT_RUN |
| N08 | [Execution](EXECUTION_POLICY.md), [agents](AGENT_CONTRACTS.md) | A06,A23,A31,A36 | NOT_RUN |

## Coverage accounting
22 requirement identities (14 functional + 8 nonfunctional); 36 scenario-level acceptance cases; each requirement has at least one mapped case. This is identity-level documentary coverage only, not exhaustive atomic coverage or certified semantics. G00-02 adds cases A24–A36 without retiring any prior case. No runtime execution, external adapter verification, quantitative performance baseline or independent acceptance.

## Change control
A requirement change must update its design owner, impacted acceptance predicates, evidence channels and trace row in one reviewed revision. Keep retired IDs with disposition rather than reusing them. Orphan requirements/cases block qualification. Future fixture granularity should bind each atomic requirement predicate to specific observation source, coverage and oracle independence, with exact fixture IDs.

See [owner gates](../planning/OWNER_AUTHORIZATION.md).

## G00-02 traceability delta
The revised candidate preserves all 22 requirement IDs and 23 original scenario IDs, adds 13 scenario-level contracts, and maps each new case bidirectionally to its originating requirements. The [qualification register](ACCEPTANCE_CRITERIA.md#g00-02-qualification-register) connects nine material findings to remediated design authorities and case IDs. Identity-level mapping is not an atomic semantic coverage proof. G01 must decompose compound requirements and cases into atomic predicates, exact oracle/channel contracts, applicability exclusions and independent evidence-binding records. Owner disposition and independent review remain separate.
