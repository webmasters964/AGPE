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
    B --> C{Scope and policy decision}
    C -->|Allowed| E[Execute]
    C -->|Approval required| D[Request human decision]
    C -->|Prohibited or unresolved| H[Stop and report]
    D -->|Valid permitted approval| E
    D -->|Declined or absent| H
    E --> F[Review and verify]
    F --> G[Deliver results and limitations]
```

For a simple, low-risk task, one assistant can handle the entire workflow. Use research, critic and risk checks before consequential actions when warranted; use learning only when verified outcomes support a useful improvement. Use separate roles only when the complexity of the task warrants them. Obtain the human decision required by the applicable policy for new scope or consequential actions. Do not repeat valid approvals for routine work, and never use approval to bypass a prohibition.

For building or operating AI agents, see the [Agent Development Lifecycle (ADLC)](GOVERNANCE.md#agent-development-lifecycle-adlc-how-it-works). It complements the task workflow without adding approvals to routine work. Use the [agent harness design guidance](GOVERNANCE.md#agent-harness-working-rules-design-build-and-evaluate) for runtime control requirements, the [agent evaluation guidance](GOVERNANCE.md#agent-evaluations-evals-evaluate-and-operate) for evidence-backed testing, and the [skill quality and improvement guidance](GOVERNANCE.md#skill-quality-and-continuous-improvement) for refining instructions from actual usage. These are documentation patterns, not implemented runtime controls.

## Agent functions

| Agent | Function |
|---|---|
| [Planner Agent](agents/planner.md) | Task decomposition and execution planning. |
| [Research Agent](agents/research.md) | Evidence collection and validation. |
| [Critic Agent](agents/reviewer.md) | Challenge proposed decisions and review outcomes; independence must be established where required. |
| [Risk Agent](agents/risk.md) | Risk and consequence assessment. |
| [Governance Agent](agents/governance.md) | Policy and authorization evaluation. |
| [Executor Agent](agents/execution.md) | Controlled tool execution. |
| [Verification Agent](agents/verifier.md) | Acceptance testing and evidence verification. |
| [Learning Agent](agents/learning.md) | Evidence-based improvement proposals. |
| [Human Controller](agents/human-approval.md) | Final human authority and exception handling; the file supports the human, not an automated approver. |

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

## AI agent compatibility

AGPE provides one shared [agent-neutral skill](.agents/skills/agpe/SKILL.md) and a thin [Claude Code entry point](.claude/skills/agpe/SKILL.md). Both reuse the same nine Markdown role files.

| Assistant | Skill location |
|---|---|
| Codex | `.agents/skills/agpe/SKILL.md` |
| Cursor | `.agents/skills/agpe/SKILL.md` |
| GitHub Copilot | `.agents/skills/agpe/SKILL.md` |
| Pi | `.agents/skills/agpe/SKILL.md` |
| Antigravity | `.agents/skills/agpe/SKILL.md` |
| OpenCode | `.agents/skills/agpe/SKILL.md` |
| Claude Code | `.claude/skills/agpe/SKILL.md` |

These are the installation targets described by [Library Skills](https://library-skills.io/use/); actual discovery and invocation depend on each assistant and version. Compatibility has not been runtime-tested.

For the six agent-neutral assistants, open the AGPE checkout or copy its `.agents/skills/agpe/` directory into your development project. The shared skill works on its own; the original AGPE checkout is optional for expanded role guidance. Do not replace the development project's own AGENTS.md. Invoke the AGPE skill using the assistant's supported mechanism, or explicitly ask it to read the skill and follow it for the requested task.

## Claude Code quick start

AGPE includes a native, manually invoked [Claude Code entry point](.claude/skills/agpe/SKILL.md) that loads the shared skill and its optional role guidance. Open the AGPE checkout in Claude Code, then type:

```text
/agpe Review the requested task and complete only authorized work.
```

To use it from a separate project, start Claude Code there with the AGPE checkout as an additional directory:

```powershell
# Windows
claude --add-dir "C:\path\to\AGPE"
```

```bash
# Linux / macOS
claude --add-dir "/path/to/AGPE"
```

Then invoke `/agpe` with your actual task and boundaries. Keep the AGPE checkout intact; the skill references its existing Markdown files. Confirm the skill is listed with `/skills`. See the [Claude Code skills guide](https://code.claude.com/docs/en/skills).

### Agent Skills standard

AGPE uses the open [Agent Skills specification](https://agentskills.io/specification): a skill directory with a `SKILL.md` containing YAML metadata and Markdown instructions. The shared skill has the required name and description, an Apache-2.0 license and compatibility metadata, and loads optional role details only when needed. It has no required scripts, assets or automatic tool grants.

Library Skills uses this same format for skills distributed inside installed Python or Node.js packages. AGPE currently provides a portable repository skill, not a published Python or npm package. No packaging work or package registration is required to copy and use the shared skill.

### Optional: Library Skills

[Library Skills](https://library-skills.io/use/) discovers skills bundled with installed project dependencies. Run it from the development project, not the documentation-only AGPE checkout. Choose `.agents/skills` for the six agent-neutral assistants, or `.claude/skills` for Claude Code.

Choose one command matching your project's tooling:

```powershell
# Agent-neutral target
uvx library-skills
# or
npx library-skills

# Include Claude Code as well when needed
uvx library-skills --claude
# or
npx library-skills --claude
```

For an unattended sync, add `--yes`; on Windows, add `--copy` if symbolic links are unavailable. Library Skills is optional and does not install the hand-authored AGPE skill itself. Review any third-party skills before using them.

## Repository structure

```text
AGPE/
├── .agents/
│   └── skills/
│       └── agpe/
│           └── SKILL.md
├── .claude/
│   └── skills/
│       └── agpe/
│           └── SKILL.md
├── README.md
├── AGENTS.md
├── GOVERNANCE.md
├── LICENSE
├── agents/
│   ├── planner.md
│   ├── research.md
│   ├── reviewer.md
│   ├── risk.md
│   ├── governance.md
│   ├── execution.md
│   ├── verifier.md
│   ├── learning.md
│   └── human-approval.md
└── prompts/
    ├── task.md
    ├── review.md
    └── approval.md
```

## Status and boundaries

AGPE is a documentation and prompt toolkit, not a running policy engine. Markdown instructions do not provide deterministic enforcement, authenticated approval, tool isolation, or independent acceptance. The safeguards of the host project and assistant remain necessary.

## License

[Apache License 2.0](LICENSE).
