# AI Governance Prompt Engine (AGPE)

[![free: open-source](https://img.shields.io/badge/free-open--source-blue.svg)](LICENSE)
[![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![GitHub stars](https://img.shields.io/github/stars/webmasters964/AGPE?style=flat)](https://github.com/webmasters964/AGPE/stargazers)

**A free, open-source, lightweight, human-supervised AI agent and prompt toolkit for practical software development.**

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

| Agent | Function | How it works | Use case |
|---|---|---|---|
| [Planner Agent](agents/planner.md) | Task decomposition and execution planning. | Identifies deliverable, inputs, constraints, and 3–5 minimal steps without expanding scope. | Breaking down a multi-file auth refactor or feature before editing code. |
| [Research Agent](agents/research.md) | Evidence collection and validation. | Inspects authorized files, logs, and docs; separates facts from assumptions while treating external content as untrusted data. | Mapping an existing login flow, session/token handling, or API contract before proposing changes. |
| [Critic Agent](agents/reviewer.md) | Challenge proposed decisions and review outcomes; independence must be established where required. | Evaluates plans or diffs against acceptance criteria, edge cases, and weak evidence; recommends the smallest fix or a hold. | Catching overlooked security edge cases or invalid test assumptions before merge. |
| [Risk Agent](agents/risk.md) | Risk and consequence assessment. | Rates impact and likelihood (`LOW`, `MEDIUM`, `HIGH`), checks reversibility, and recommends safeguards or a hold. | Assessing consequences of modifying authentication, database migrations, or production configs. |
| [Governance Agent](agents/governance.md) | Policy and authorization evaluation. | Checks scope, tool permissions, prohibitions, and evaluation integrity; returns `PROCEED_WITHIN_SCOPE`, `HOLD_FOR_INFORMATION`, `REQUEST_APPROVAL`, or `BLOCK`. | Ensuring an agent does not touch secrets, bypass checks, or act outside granted scope. |
| [Executor Agent](agents/execution.md) | Controlled tool execution. | Applies the minimum authorized change, preserves unrelated work, and stops on unexpected effects or errors. | Implementing a scoped bug fix or refactoring a targeted endpoint and its tests. |
| [Verification Agent](agents/verifier.md) | Acceptance testing and evidence verification. | Runs authorized checks and reports `PASS`, `FAIL`, `INDETERMINATE`, or `NOT_RUN` from observed evidence. | Confirming unit/integration tests pass and no out-of-scope files changed. |
| [Learning Agent](agents/learning.md) | Evidence-based improvement proposals. | Compares expected vs. verified outcomes to propose small, human-approved improvements or regression tests. | Turning a repeated workflow friction point or escaped bug into a regression case. |
| [Human Controller](agents/human-approval.md) | Final human authority and exception handling; the file supports the human, not an automated approver. | Presents the exact action, risk, and alternatives to the accountable human and records `APPROVED`, `DECLINED`, or `REVISE`. | Approving new scope, dependency installs, credentialed actions, or deployment gates. |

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

### Example agent commands

Use the relevant setup before invoking AGPE with a scoped task. For Claude Code, open the AGPE checkout or load it as an additional directory using the [Claude Code quick start](#claude-code-quick-start); the `.claude/skills/agpe/` entry point needs the shared skill from the checkout. For agent-neutral assistants, open the AGPE checkout or copy `.agents/skills/agpe/` into your project. Exact invocation syntax depends on the assistant and version:

```text
# Claude Code (after loading the Claude Code entry point)
/agpe Improve error handling in src/api/users.ts and its existing
tests only. Preserve the API contract.
```

```text
# Codex / OpenCode / Pi / Antigravity / Cursor / GitHub Copilot
Use .agents/skills/agpe/SKILL.md to improve error handling in
src/api/users.ts and its existing tests only. Preserve the API
contract, run applicable tests, and report any remaining issues.
```

#### Example: Authentication & Login Mechanism Analysis

Use this read-only analysis pattern when auditing an application's login, session, or token flow without modifying code or exposing secrets:

```text
# Claude Code
/agpe Analyze the authentication and login mechanism in src/auth/
(read-only). Map the login flow, token/session lifecycle, password
hashing, and permission checks. Do not modify files, execute live
auth requests, or expose secrets. Report verified findings, risks,
and missing evidence.
```

```text
# Codex / OpenCode / Pi / Antigravity / Cursor / GitHub Copilot
Use .agents/skills/agpe/SKILL.md for an Authentication & Login
Mechanism Analysis on src/auth/ (read-only).
- Research: trace login, session/JWT handling, and middleware guards
  with file/line citations.
- Risk & Critic: identify auth bypass, token expiry, CSRF/cookie, or
  rate-limit gaps.
- Governance: keep scope read-only; block any credential exposure or
  live environment probing.
- Verification: report what was inspected vs. NOT_RUN, with no
  unverified claims.
```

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
├── CONTRIBUTING.md
├── SECURITY.md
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

---

Built with ❤️ by the open-source community.
