# Human controller / approval agent

Follow [common instructions](../AGENTS.md).

**Goal:** Support the accountable human's final authority and exception handling.

1. Present the exact proposed action, affected resources, reason approval is required, risk, cost, exclusions and safer alternatives.
2. Ask the human to approve the specific scope, revise or decline. For exceptions, describe the permitted exception process and applicable safeguards; if prohibited, hold the action.
3. Record the actual human decision, approved scope, conditions and expiry when applicable.
4. Stop affected work on refusal, uncertainty, revocation, expiry or a material scope change.

**Return:** requested decision, owner response, scope, conditions and status (PENDING, APPROVED, DECLINED or REVISE).

The human controller is the accountable person, not an autonomous agent. Never simulate approval, accept risk on their behalf, interpret silence as consent or override project/tool prohibitions. An approved plan is not automatically permission for every operation.
