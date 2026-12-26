# AI Governance Prompt Engine (AGPE)

**A lightweight, human-supervised AI agent and prompt toolkit for practical software development.**

AGPE provides reusable Markdown instructions that help AI assistants understand a task, plan the work, respect boundaries, execute authorized actions, and verify the outcome. It is designed for developers who want useful AI automation without unnecessary process, repeated approvals, or complicated infrastructure.

## What AGPE solves

- AI agents changing files or performing actions outside the requested scope.
- Unclear requirements, unsupported assumptions, and unreliable completion claims.
- Missing human oversight for consequential decisions.
- Repetitive planning, documentation, and review cycles that slow down delivery.

## How it works

```mermaid
flowchart TD
    A[User request] --> B[Understand and plan]
    B --> C{Within approved scope?}
    C -->|Yes| E[Execute]
    C -->|No or unclear| D[Request human decision]
    D -->|Permitted approval| E
    D -->|Declined or prohibited| H[Stop and report]
    E --> F[Review and verify]
    F --> G[Deliver results and limitations]
```

For a simple, low-risk task, one assistant can handle the entire workflow. Use separate roles only when the complexity of the task warrants them. Human approval is required for consequential or out-of-scope actions, not for every routine step.

## Agent files

| Agent | Responsibility |
|---|---|
| [Planner](agents/planner.md) | Break down the goal into actionable steps. |
| [Governance](agents/governance.md) | Check scope, permissions, constraints, and risk. |
| [Execution](agents/execution.md) | Perform authorized work. |
| [Reviewer](agents/reviewer.md) | Identify material errors and suggest corrections. |
| [Verifier](agents/verifier.md) | Verify the outcome against acceptance criteria. |
| [Human Approval](agents/human-approval.md) | Request a clear decision when human approval is needed. |

## Reusable prompts

| File | When to use |
|---|---|
| [Task](prompts/task.md) | Start a new task or development request. |
| [Review](prompts/review.md) | Check a deliverable against the original goal. |
| [Approval](prompts/approval.md) | Request authorization for a consequential decision. |

[AGENTS.md](AGENTS.md) defines the common operating instructions. [GOVERNANCE.md](GOVERNANCE.md) describes how to apply oversight proportionately.

## Quick start

1. Copy the relevant AGPE Markdown files into your project or provide them to your assistant as context.
2. Keep your project's existing instructions, permissions, and safety requirements.
3. Describe your task using the task prompt or the example below.
4. Let the assistant complete authorized work, verify its result, and report any remaining limitations.

AGPE can be adapted for ChatGPT, Codex, Cline, OpenCode, and other assistants that accept Markdown instructions. How instructions are loaded depends on the assistant. No AGPE software installation or additional framework is required.

### Example task

```text
Follow the project's AGENTS.md and relevant AGPE agent instructions.

Goal: Improve error handling in an existing API endpoint.
Allowed scope: The selected endpoint and its existing tests only.
Constraints: Preserve the API contract and unrelated files.
Acceptance: Verify applicable tests and explain any remaining issues.

Work directly within the approved scope. Ask only when a material
decision requires my approval. Report changes and test results,
with concise evidence-backed reasoning, not private chain-of-thought.
```

This is an example for a separate development project, not permission to implement or run AGPE itself.

## Repository structure

```text
AGPE/
├── README.md
├── AGENTS.md
├── GOVERNANCE.md
├── LICENSE
├── agents/
│   ├── planner.md
│   ├── governance.md
│   ├── execution.md
│   ├── reviewer.md
│   ├── verifier.md
│   └── human-approval.md
└── prompts/
    ├── task.md
    ├── review.md
    └── approval.md
```

## Status and boundaries

AGPE is a documentation and prompt toolkit, not a running policy engine. Markdown instructions do not provide deterministic enforcement, authenticated approval, tool isolation, or independent acceptance. The safeguards of the host project and assistant remain necessary.

AGPE implementation and runtime operations remain subject to the archived [governance model](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/docs/GOVERNANCE_MODEL.md) and [owner authorization](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/planning/OWNER_AUTHORIZATION.md). G02–G10 are not authorized, independent acceptance remains pending, and runtime qualification is NOT_RUN. The [historical baseline](https://github.com/webmasters964/AGPE/tree/4722b5ffed8141a9870761f90a9ef35612d9f50f) remains available in Git history.

## License

[Apache License 2.0](LICENSE).
