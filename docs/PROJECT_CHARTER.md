# Project charter

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Problem
AI agents can produce plausible plans without proof, mistakes can propagate across tools, and unrestricted automation can cause unauthorized effects. Human approval alone is also insufficient when it is generic, stale or disconnected from the actual operation. AGPE establishes a control plane around AI-assisted execution.

## Desired outcomes and proposed measures
| Outcome | Qualification measure |
|---|---|
| Boundary enforcement | All specified unauthorized-action fixtures deny before effect |
| Accountable human control | Every approval-required executed operation has an active, exact-scope approval and permit |
| Reliable completion | Every completed task has authoritative evidence of all acceptance predicates |
| Recoverable execution | Uncertain outcomes remain held until reconciled; no blind repeat |
| Reduced supervision burden | Measure approval frequency and human review time by risk category; no target until pilot baseline |
| Controlled improvement | Every activated policy/prompt change has owner approval, provenance and regression evidence |

These are design acceptance goals, not observed outcomes. No runtime baselines exist.

## Stakeholders
Owner: defines scope, risk tolerance and authorizes stages. Operator: monitors tasks, pauses and investigates. Approver: grants or rejects exact operations within delegated authority. Policy administrator: proposes policy revisions, cannot approve own conflicting changes. Independent reviewer: qualifies controls and evidence. Agents: propose or verify within limited identities. Executor: operates only under valid permits.

## Scope and exclusions
In scope: task envelope, prompt registry, model routing boundaries, planning, evidence, deterministic policy, approval lifecycle, execution gateway, audit, persistence, recovery and change governance. Out of scope: production application features, automatic unrestricted financial execution, collection of private reasoning, mandatory external services, guarantees of agent correctness or compliance.

## Decision ownership
Owner authorizes stages and appoints approvers. Deterministic policy cannot be overridden by model recommendations or a routine approval. Changes to hard-deny rules require an explicitly approved new policy baseline, never an operation-level exception. Risk classification can be escalated but not downgraded by a model.

## Constraints
Standalone, multi-domain, self-hostable, no Redis requirement, provider-neutral. Prefer existing subscription-based tools subject to applicable terms and actual capabilities; no promise of unlimited or unattended usage.

## Closure rule
Foundation closure requires owner review of all documents, resolved material contradictions, and recorded disposition. Runtime qualification requires later authorized implementation with tests. See [PRD](PRD.md) and [owner gates](../planning/OWNER_AUTHORIZATION.md).

## Qualification boundaries and measures
Baseline counters are scenario-level, not statistical evidence of safety. Define denominators before execution: forbidden-effect fixtures with complete independently observed outcomes / applicable forbidden-effect fixtures; exact-approval executions / all approval-required executions; resolved unknown effects / all unknown effects; independently qualified completion / all reported completed tasks. Report numerator, denominator, exclusions, and INDETERMINATE counts separately. A missing result is not a pass, and 0 applicable cases does not imply 100% safety.
The owner can accept a documentary foundation while leaving runtime controls unqualified; production readiness requires subsequent gates. New external publication beyond the approved documentation contribution, scope expansion and policy activation remain separate owner decisions.

## G01 scope and assurance
Owner acceptance of G00-02 is acceptance of the documentary baseline only, not independent semantic correctness, performance, security or executable controls. G01 defines logical interfaces, data constraints, authority rules, canonical inputs and acceptance fixtures. It does not select production credentials, install dependencies, commission any adapter or approve an actual effect. Design choices such as SHA-256, UTF-8 canonical profile, safe integer units and strict role aggregation are proposed protocol v1 choices. Exact cross-language compatibility, adapter semantics and independent fixture correctness require later qualification.

## G01-Q01 assurance disposition
PR #3 publication establishes an exact design baseline, not owner acceptance of G01 or implementation authority. The authorized qualification reviews the existing 108 candidate assertions, rule precedence, canonical vectors and evidence profiles. Counters are documentary inventory: reviewed candidates, derived leaf predicates, lexical/digest vectors and profile links. Report them separately from tested fixtures, observed effects and actual risk-control efficacy. A leaf's PASS requires qualified independent evidence under its specific variant; a document check cannot produce that result. Open adapter-specific schemas, source authority and visibility/finality horizons are explicitly unresolved.

## G01-Q02 assurance boundary
The final documentary candidate is intended for owner disposition and separate independent review. Publication of prior specification/remediation is not approval of runtime readiness. No actual credentials, observer endpoints, adapter visibility horizons, independent evidence custody or production performance measured. Report documentary binding counts as inventory, not safety denominators; only run applicable qualified fixtures after separate authorization. A test that requires one authorized claim must not pass merely because zero claims occurred. A negative effect or data-leak check needs independent complete coverage, not absence of logs. Explicitly expose unresolved preconditions rather than fabricate source availability.

## IR01-R01 assurance boundary
The original frozen G01 documentary closure remains historical, with limitations. The [remediation candidate](REQUIREMENT_TRACEABILITY.md#ir01-r01-remediation-traceability) addresses recorded non-independent findings only; corrections are proposed normative design, not observed efficacy. Independent documentary review, owner dispositions and empirical qualification remain separate; all implementation gates preserved.
