---
name: agpe
description: Run a user-requested task with proportionate planning, evidence, risk checks, human oversight, controlled execution, and verification using AGPE.
argument-hint: "[task and scope]"
disable-model-invocation: true
---

# AGPE task workflow

Task: $ARGUMENTS

The AGPE repository is three directories above `${CLAUDE_SKILL_DIR}`. Read its `AGENTS.md` and `GOVERNANCE.md`. Also follow the active project’s own instructions, tool permissions, and safety constraints. AGPE-specific implementation restrictions apply to AGPE itself; using this skill does not grant permission to implement it or override another project’s controls.

If the task is missing or its scope is materially unclear, ask one focused question. Otherwise, use the smallest workflow that achieves the requested outcome.

## Select only needed roles

Read relevant files from the AGPE repository’s `agents/` folder:

| Role | File | Use when |
|---|---|---|
| Planner | `planner.md` | The task needs decomposition. |
| Research | `research.md` | Facts or technical evidence need validation. |
| Critic | `reviewer.md` | A significant proposal or result needs challenge. |
| Risk | `risk.md` | A change has material consequences or uncertain effects. |
| Governance | `governance.md` | Scope, policy or authorization must be evaluated. |
| Executor | `execution.md` | Performing authorized work. |
| Verification | `verifier.md` | Checking acceptance criteria and observed results. |
| Learning | `learning.md` | Verified outcomes support a material improvement proposal. |
| Human Controller | `human-approval.md` | A new consequential decision requires actual human authority. |

## Execute

1. Identify goal, allowed scope, constraints and acceptance criteria. Use `prompts/task.md` when helpful.
2. Plan briefly if needed; research, challenge and assess risk proportionately.
3. Check actual permissions before action. Ask the human using `prompts/approval.md` when necessary. Stop if prohibited or required authorization is absent.
4. Execute only authorized work. Avoid unrelated changes and preserve existing controls.
5. Verify the outcome against acceptance criteria using available evidence; use `prompts/review.md` for a material review.
6. Report completed work, changes, actual verification, unresolved limitations and any useful improvement proposal. Stop after delivery.

One assistant may perform several roles. No role is automatically an independent reviewer or an authenticated human controller. Do not disclose private chain-of-thought, fabricate evidence, bypass permission prompts or assume approval. No hooks, automatic tool grants, background execution or software installation are required by this skill.
