# Requirement traceability

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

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
The revised candidate preserves all 22 requirement IDs and 23 original scenario IDs, adds 13 scenario-level contracts, and maps each new case bidirectionally to its originating requirements. The [qualification register](ACCEPTANCE_CRITERIA.md#g00-02-qualification-register) connects nine material findings to remediated design authorities and case IDs. Identity-level mapping is not an atomic semantic coverage proof. G01 supplies three atomic assertion candidates per parent, logical observation profiles and deterministic rule/approval/claim contracts. Exact per-requirement atomic semantic coverage, concrete adapter-specific oracle horizons and independent evidence bindings remain unqualified. Owner disposition and independent review remain separate.

## G01 contract and atomic candidate mapping
Preserve the 22 requirement identities, 36 scenario IDs and 83 requirement-to-parent-case links. Each Axx parent has Axx.P01–P03 child IDs in the [atomic candidate register](ACCEPTANCE_CRITERIA.md#g01-atomic-candidate-register). Parent-to-child mappings are exactly 108; inherited requirement-to-child associations are 249 (83 x 3). Inheritance means candidate applicability at parent level; it is not evidence every child independently tests every inherited requirement. Each child has explicit observation profile IDs; profiles are logical authority contracts, not qualified running channels.
| Requirements | G01 specification IDs | Qualification |
|---|---|---|
| R01–R03 | P01–P07, proposal.v1, OP01–OP02 | Candidate specified |
| R04–R05 | P08–P10, H01–H06, X01–X05, CV01–CV09 | Candidate specified |
| R06,R09,N01–N03,N08 | X01–X07, OP04–OP07 | Candidate specified |
| R07,R08,N06 | OP06–OP09, audit.v1 | Candidate specified |
| R10,N04 | S01–S07, OP01/OP12 | Candidate specified |
| R11,R12,N05 | invocation/proposal schema, activation predicates, OP10 | Candidate specified |
| R13,R14,N07 | UI/release contract, OP11–OP12 | Candidate specified |
No independent semantic acceptance, renderer qualification or runtime result. G01 owner disposition open. Exact schemas for real adapters, final profile time horizons, concrete evidence joins and exhaustive atomic requirement predicate coverage remain pending.

## G01-Q01 assertion qualification mapping
Original 22 requirement IDs, 36 scenario IDs, 83 requirement-to-scenario links, 108 original Axx.Pnn candidates and 12 OP profiles retained. Each original candidate maps to the Lnn leaves in the [qualification register](ACCEPTANCE_CRITERIA.md#g01-q01-assertion-qualification-register): 150 leaf identities, 150 leaf-to-candidate links and 237 leaf-to-observation-profile links. 39 original candidates have two or more leaves. These are identity-level candidate associations, not per-requirement independent semantic proof. Existing inherited 249 requirement-to-candidate links remain unchanged; no claim of leaf-level requirement coverage certification. Rule precedence RP01–RP08 and raw vector CV01–CV15 (including CV05/CV06 named variants) are supplementary documentary cases, not new parent scenario IDs. Real adapter profile qualification, exact horizons, concrete observation record joins, cross-language serializer correctness, independent acceptance, Mermaid rendering and runtime testing remain open.

## G01-Q02 final documentary binding map
Preserve 22 requirement IDs, 36 parent cases, 83 requirement-parent links, 108 original candidates, 150 prior leaf IDs and 237 prior leaf-profile associations. Add five leaf IDs; current leaf count 155, current explicit binding count 259. Each leaf retains its original parent candidate; each binding uses B-leaf-profile ID in the [final evidence-binding register](ACCEPTANCE_CRITERIA.md#g01-q02-final-evidence-binding-register), with [logical selector and window catalog](EVIDENCE_MODEL.md#g01-q02-evidence-binding-contract). Binding roles: 155 direct, 96 corroborating, 8 gap witnesses. Source profiles and previous IDs not retired. No actual record or receipt is joined; concrete field paths/values, fixture execution identity, real adapter horizons, collector independence and qualified evidence remain pending. Do not misrepresent inherited requirement links or leaf bindings as exhaustive semantic coverage. Owner and independent review next; implementation gates closed.

## IR01-R01 remediation traceability
Source findings: [Issue #6 review comment](https://github.com/webmasters964/AGPE/issues/6#issuecomment-8057630915). Frozen commit 4e3e3e657c36bf775904d3f048bbccba745aee47 / tree fb11a776098df8b267bf11a98279ce1ed12bb5c5; new candidate is separate. Each row is **DOCUMENTARY_REMEDIATION_PROPOSED**; not owner accepted, independent accepted, empirically proven or closed. Linked candidate headings and supplementary IDs are the documentary evidence; source findings retain frozen permalinks and counterexamples in the issue.
| Finding | Affected requirements / parent cases | Candidate normative remediation | Supplementary variant IDs / residual obligation |
|---|---|---|---|
| IR01-AI-F01 | R03,R04,R05,N01 / A04,A24,A26,A27 | [P09a/P09b and RP09–RP12](GOVERNANCE_MODEL.md#ir01-r01-deterministic-admission-clarifications); preserve observed independent block/hold priority | R01-A01–A04; exercise combined-failure rule vector and scoped lookup coverage |
| IR01-AI-F02 | R04,R07,R10 / A04,A08,A25,A35 | [Snapshot manifest](EVIDENCE_MODEL.md#ir01-r01-authoritative-snapshot-manifest), [H01/H04](HITL_PROTOCOL.md#ir01-r01-authoritative-approval-evidence) and P06 | R01-A05–A07; source field paths, request digest bytes, recomputation/freshness and independent custody unqualified |
| IR01-AI-F03 | R05,R06,N08 / A05,A06,A27,A31 | [ISSUE versus CLAIM budget](EXECUTION_POLICY.md#ir01-r01-phase-specific-reservation), P07, X01/X03/X07 | R01-B01–B04; transaction, ledger and billing observations not executed |
| IR01-AI-F04 | R05,R09,N01 / A10,A18,A26,A27,A28 | [Shared global guard](ARCHITECTURE.md#ir01-r01-control-serialization), P04 and stop rules | R01-B05–B08; prove CAS conflict/race ordering and restore high-water, real remote fencing separate |
| IR01-AI-F05 | R02,R03,R05 / A05,A18,A24 | [P04 dependency gate](GOVERNANCE_MODEL.md#ir01-r01-deterministic-admission-clarifications), [immutable graph](EXECUTION_POLICY.md#ir01-r01-dependencies-and-logical-ownership) | R01-B09–B12; actual graph, source revisions and conflict ordering not tested |
| IR01-AI-F06 | R05,N01 / A05,A32 | [External progress without circular setup](EXECUTION_POLICY.md#ir01-r01-external-outcome-qualification); A05.P03.L01 and B-A05.P03.L01-OP06 refined | R01-C01–C02; actual qualified completion bound and oracle coverage open |
| IR01-AI-F07 | R06,R07,N03 / A07,A19,A35 | [Paired outcome verdicts](EVIDENCE_MODEL.md#ir01-r01-cross-source-outcome-verdicts); A07.P03.L01/L02 and A19.P01.L01 corroboration strengthened | R01-C03–C04; independent outcome/receipt correlation, provider finality and partial-effect specific field map open |
| IR01-AI-F08 | R04,R09,R13 / A14,A26 | [Unknown vs outage](EVIDENCE_MODEL.md#ir01-r01-cross-source-outcome-verdicts); A26.P03.L01/L02 available-unknown; G outage variants separate | R01-C05–C07; real provider gap, monitor coverage and UI source mapping open |
| IR01-AI-F09 | R02,R04,R05 / A02,A25 | [Schema/profile mapping and CV16–CV19](EXECUTION_POLICY.md#ir01-r01-digest-profile-mapping); H01 version match | R01-D01–D02; actual parser/registry and cross-language conformance NOT_RUN |
| IR01-AI-F10 | R04,R05,R06,R10 / A30 | [Immutable key ownership](EXECUTION_POLICY.md#ir01-r01-dependencies-and-logical-ownership), [guard transaction](ARCHITECTURE.md#ir01-r01-control-serialization) | R01-D03–D05; actual unique index, replay authorization and provider dedup retention open |
| IR01-AI-F11 | R14 / A15,A36 | [Three separately authorized checkpoints](../planning/DEVELOPMENT_ROADMAP.md#ir01-r01-documentary-versus-empirical-exit), [owner record](../planning/OWNER_AUTHORIZATION.md#ir01-r01-owner-authorization-and-frozen-history) | R01-E01; independent reviewer unappointed; owner disposition and all empirical qualification pending |

All supplementary R01 variants are in the [acceptance register](ACCEPTANCE_CRITERIA.md#ir01-r01-supplementary-fixture-contracts), with named predicate-level observation roles and explicit gaps. The existing 22 requirements, 36 parent scenarios, 108 original candidate identities, 155 base leaves and 259 base binding identities remain historical foundation; supplementary variants are additional documentary obligations, not a newly audited completeness denominator. Candidate changes are targeted to F01–F11, not another inventory audit. Historical findings severity/disposition remain unchanged in Issue #6; require owner disposition and independent review to resolve acceptance.
