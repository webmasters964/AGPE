# Evidence and verification model

> AGPE | G00-01 | v0.1-documentation | 2026-12-25 | Design candidate; runtime NOT_RUN

## Observation versus assertion
An observation records what an identified source actually returned. An assertion applies a predefined predicate to qualified observations. Agent explanation, generated code, tool status and self-reported success are diagnostic unless qualified as authoritative for that specific predicate. Preserve original references, contradictory evidence and uncertainty.

## Evidence record
Required fields: evidence_id, tenant_id, task_id, operation_id where applicable, attempt_id, observation_channel, source identity, source record/resource ID and version, collection method, collector principal, observed_at, collected_at, coverage_window, correlation keys, payload hash, protected payload reference, schema version, freshness bound, authority class (AUTHORITATIVE/DIAGNOSTIC), integrity validation, access classification. Store only necessary data; use hash or redacted facts for sensitive records. Hashes prove integrity of captured content, not factual truth.

## Acceptance predicate contract
Each predicate has predicate_id, requirement ID, expected condition, authoritative channel, correlation keys, coverage window, freshness limit, independence rule, missing/conflicting observation treatment and permitted tolerance. Freeze predicates before dispatch. Independent observer should obtain state via separate read credentials/channel not controlled by agent that performs effect. For low-risk tasks one qualified tool receipt may suffice only if explicitly allowed by predicate; critical negative-effect checks require complete authoritative coverage.

| Result | Rule |
|---|---|
| PASS | All required authoritative evidence valid, correlated, fresh and condition holds |
| FAIL | Qualified evidence demonstrates predicate violation |
| INDETERMINATE | Missing, stale, contradictory, incomplete or insufficiently independent evidence |
| NOT_RUN | No evaluation performed |

Absence of log entry does not prove no side effect unless observation window completeness, source authority and correlation are established. Shared evidence satisfies multiple predicates only when each predicate independently meets its authority/coverage requirements.

## Example verification pattern
For a denied write: observe gateway denial decision correlated by operation ID; independently read target version before and after the full dispatch/retry window; inspect authoritative write audit for the exact resource and operation; verify no side effect. A gateway denial alone cannot prove target unchanged. If observers unavailable, result INDETERMINATE.

## Completion gate
All task acceptance predicates PASS; no unresolved partial or uncertain effect relevant to task; audit/receipt integrity intact; required review complete. Verification failure goes to remediation proposal, not automatic retry. Completion is an authoritative control-plane transition, not a model claim.

See [acceptance](ACCEPTANCE_CRITERIA.md), [execution](EXECUTION_POLICY.md), [memory](MEMORY_MODEL.md).
