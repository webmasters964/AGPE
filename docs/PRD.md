# Product requirements document

> AGPE | IR01-R01 | v0.6-documentation | 2026-12-25 | Documentary remediation candidate; independent acceptance PENDING; runtime NOT_RUN

## Product users and journeys
- Owner creates a task with allowed reads/writes, budgets and acceptance criteria; sees a plan, risks, evidence and the authority needed.
- Approver reviews a specific operation, side effects, expiry and rollback limitations; approves or rejects with identity recorded.
- Operator monitors progress, pauses execution and resolves uncertain receipts without repeating effects blindly.
- Reviewer traces decisions, evidence, policy revision and actual outcomes; can reject completion even after successful tool invocation.

## Functional requirements
| ID | Requirement |
|---|---|
| R01 | Authenticate principals; register tenant-scoped, versioned task scope and acceptance predicates. |
| R02 | Produce schema-validated proposals with observations, evidence, uncertainty, alternatives and bounded actions. |
| R03 | Evaluate active policy deterministically; deny unknown, conflicting or out-of-scope operations. |
| R04 | Obtain exact-operation, identity-bound, expiring approvals at required levels; support rejection and revocation. |
| R05 | Issue single-use permits; validate scope, digest, current policy, approval, budgets and fencing immediately before effects. |
| R06 | Reserve resources atomically, persist intent and receipts, reconcile uncertain outcomes without unsafe retries. |
| R07 | Verify authoritative observations against explicit predicates; withhold completion for missing or conflicting evidence. |
| R08 | Maintain correlated, access-controlled, append-only logical audit with integrity and sensitivity controls. |
| R09 | Provide task pause, cancellation, kill switch and recovery; never imply reversible effects are automatically undone. |
| R10 | Enforce least privilege, tenant isolation, data minimization, untrusted content handling and constrained tools. |
| R11 | Manage versioned prompts, model adapters and memory with provenance, expiry, review and rollback governance. |
| R12 | Permit learning proposals but prohibit automatic activation of policy, prompt or authorization changes. |
| R13 | Provide operator and approver views with accurate status, impact, outstanding approvals and unknown outcomes. |
| R14 | Validate contract compatibility and record acceptance results for each authorized release; keep documentary and runtime status distinct. |

## Nonfunctional requirements
| ID | Requirement / proposed criterion |
|---|---|
| N01 | Safety: no restricted effect in negative-path acceptance fixtures; fail closed on lost policy/approval state. |
| N02 | Availability: read-only degraded operation only when independently allowed; mutating work holds on loss of control-plane integrity. |
| N03 | Durability: acknowledged control decisions and intents survive restart; ambiguous external results enter reconciliation. |
| N04 | Privacy: no hidden model reasoning, secrets or unnecessary personal data in decision records; scoped access and retention. |
| N05 | Portability: model/tool adapters satisfy versioned contracts; no provider or Redis dependency in governance semantics. |
| N06 | Observability: correlate task, operation, attempt, approval, permit, receipt, evidence and policy versions. |
| N07 | Performance: report policy and gateway latency distributions and queue delay; no unmeasured SLA. |
| N08 | Cost control: enforce configured operation, token, spend and elapsed-time budgets; unknown cost exposure blocks bounded paid operations. |

## MVP priorities
P0: R01–R10, R13–R14, N01–N06, N08. P1: R11–R12 and N07; prompt version binding is P0 even if advanced memory/learning is deferred. First pilot is read-only plus reversible mutation against a disposable sandbox, not production or trading; it requires later explicit implementation authorization.

## UX states
Task status, decision status, execution outcome and verification result are separate fields. Never label an accepted request as successfully executed. Show waiting reasons, approval expiry, effect summary, evidence gaps and safe next action.

## Acceptance
[Acceptance criteria](ACCEPTANCE_CRITERIA.md) and [traceability](REQUIREMENT_TRACEABILITY.md) define initial fixtures and mappings. All runtime results remain NOT_RUN.

## G00-02 requirement clarifications
These are refinements to existing IDs, not new requirements.
| IDs | Binding design target |
|---|---|
| R01,R03,R04 | Reject missing authenticated tenant, unresolvable risk and ambiguous scope; approval cannot open a denied operation. |
| R04,R05,R09 | Bind approval and permit to a specific attempt; consume both atomically with dispatch intent, and distinguish that local claim from a remote send. Stop fences prevent claims after the stop linearization point; in-flight work remains reconcilable. |
| R06,N03,N08 | Track reservation, committed resource use and unsettled exposure separately; an ambiguous transaction or external effect must not free capacity or allow unsafe repeats. |
| R07,R13 | Separate actual effect outcome, predicate status and task state; post-dispatch evidence hold never returns to pre-dispatch admission. |
| R08,R10,N04,N06 | Correlate authoritative event records; integrity failures, compromised observation and sensitive payload handling cannot silently pass qualification. |
| R11,R12,N05 | A candidate change is not active. Pin contracts and versions; activation or migration requires approval and revalidation. |
| R14,N07 | Record exact baseline and fixture applicability, failures and measurement context; no undocumented exception or performance guarantee. |

The [expanded acceptance register](ACCEPTANCE_CRITERIA.md) retains all existing requirement identities and records scenario-level refinements. Exhaustive atomic predicate completeness remains a G01 design target.

## G01 normative acceptance dispositions
A requirement is documentary SPECIFIED where stable design IDs and candidate assertions exist; runtime NOT_RUN remains independent. No requirement is satisfied by a successful model answer or by a documentary status. For every acceptance case, define eligible inputs and observation sources in [evidence profiles](EVIDENCE_MODEL.md#g01-observation-profiles), and preserve the original case's context and correlation keys. The [atomic candidate register](ACCEPTANCE_CRITERIA.md#g01-atomic-candidate-register) refines testable assertions; exact harness setup, adapter-specific horizons and independent review must be completed before a runtime release.
Proposed UI contract: display task_id, scope_revision, phase, admission reason, approval state and deadline, claim/receipt status, effect classification, predicate results, budget exposure and latest observation timestamp. Display UNKNOWN/INDETERMINATE without guessing a result. The UI accepts only authenticated owner/member operations; supply current revision for mutations and show version conflict without resubmitting automatically.

## G01-Q01 semantic clarification
R02/ R03: a valid model proposal never creates a decision, permit or claim; dependent rules are UNKNOWN/NOT_EVALUATED when prerequisite evaluation is unsafe, not falsely NA/PASS. R04/R05/R09: exact attempt grant and permit are rechecked and consumed atomically at claim; any subsequent send remains a separate, possibly in-flight effect. R06/N08: budget capacity is a per-unit/window invariant; no synthetic release of unknown exposure. R07/R13: an evidence conflict or incomplete coverage cannot imply PASS or COMPLETED; verification is read/evaluation only. R11/R12/R14: already pinned contract version is not replaced by a newly published candidate without governed revision. Requirement identity remains stable; derived leaf-to-parent links are candidate coverage, not certified atomic semantic coverage. The release authority must verify all applicable leaf predicates plus original parent obligations, and must treat unresolved applicability as HOLD.

## G01-Q02 acceptance consistency
R01/R03/R10 identity denial must not require resolving foreign resource metadata: a privileged independent fixture observer may verify negative target state without granting it to the actor. R04/R05/R06 positive eligibility fixtures need expected progress (one eligible claim/reservation where specified) as well as no duplicate effects. R07 negative claims, sends, mutations and leakage are distinct observables, with independent source-specific coverage; a no-claim assertion is not a no-effect assertion. R13 UI projections compare to authoritative matched revision. R14 release must hold on applicability/coverage gaps; a hold-behavior fixture can pass if independent gap witness establishes intended fault and state confirms hold, while the affected product predicate remains INDETERMINATE. Persistent record versions and status field semantics in G01-Q02 are proposed normative logical contracts, not implemented schemas.

## IR01-R01 requirement interpretation
No requirement identity is retired or added. The [finding-to-requirement and variant map](REQUIREMENT_TRACEABILITY.md#ir01-r01-remediation-traceability) refines admission, dependency/evidence, idempotency, stop and release obligations. Exact independent acceptance and measured outcomes remain unqualified; G02–G10 not authorized.
