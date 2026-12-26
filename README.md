# AI Governance Prompt Engine (AGPE)

A lightweight collection of reusable Markdown instructions for AI-assisted project work. Use it to plan tasks, stay within scope, request human approval when needed, execute authorized work, and verify results.

## Quick start

1. Give your AI assistant [AGENTS.md](AGENTS.md) as common operating instructions.
2. Describe your goal using the [task prompt](prompts/task.md).
3. Load the relevant role instructions below. One assistant can perform multiple roles for a small task; these files do not create independent reviewers.
4. Work within the authorization already granted. Ask before actions outside scope or with significant risk.
5. Review the result using [the review prompt](prompts/review.md), and report what was actually completed.

## Agent instructions

| Role | Purpose |
|---|---|
| [Planner](agents/planner.md) | Turn a request into a short actionable plan |
| [Governance](agents/governance.md) | Check scope, authority and risk |
| [Execution](agents/execution.md) | Perform authorized work |
| [Reviewer](agents/reviewer.md) | Find material defects, avoid needless review loops |
| [Verifier](agents/verifier.md) | Check acceptance criteria using evidence |
| [Human approval](agents/human-approval.md) | Ask the owner for a clear decision when needed |

See [GOVERNANCE.md](GOVERNANCE.md) for the everyday workflow and [approval prompt](prompts/approval.md) for scope or risk decisions. Adapt these Markdown files to ChatGPT, Codex, Cline, OpenCode or another assistant that supports instruction files. No special framework or installation required; Markdown prompts do not enforce runtime controls by themselves.

## Status and historical material

This is a prompt/documentation toolkit, not an implemented policy or execution engine. The existing [detailed contracts](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/docs/GOVERNANCE_MODEL.md) and [owner authorization](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/planning/OWNER_AUTHORIZATION.md) are retained in the pinned historical commit, not in the active prompt toolkit; previous README and instructions are retained in [the PR #11 historical commit](https://github.com/webmasters964/AGPE/tree/4722b5ffed8141a9870761f90a9ef35612d9f50f). These simplified prompts do not activate or waive implementation gates, independent acceptance or any actual effect permission. No use of the restricted pilot deferral is needed for this documentation contribution. Runtime NOT_RUN.
