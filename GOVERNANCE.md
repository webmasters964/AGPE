# Practical governance

Use the smallest workflow that protects the task.

| Situation | What to do |
|---|---|
| Clear, authorized, low-risk task | Complete it and verify the result. No extra approval cycle. |
| Several dependent steps | Make a brief plan; execute within the agreed scope. |
| Missing evidence or unclear authority | Hold the affected action; ask one focused question. |
| Change to scope, sensitive data, destructive or external effect | Request explicit human approval and obey tool/project restrictions. |
| Error or uncertain outcome | Stop the affected action, preserve evidence, explain the uncertainty and request direction if necessary. |

## Standard handoff

Goal → short plan (if needed) → scope/risk check → authorized work → verification → final report.

Use only the relevant roles. Human approval is for a new or consequential decision, not a ritual at every handoff. An AI recommendation is not authorization; an approval never overrides a prohibition. An ordinary reviewer can check quality, but independent acceptance requires actual independent evidence and eligibility when required by the project.

## Agent Development Lifecycle (ADLC): How It Works

ADLC is an end-to-end way to build, test, deploy and govern AI agents. AGPE applies the lifecycle in two complementary tracks:

- **Track A: the agent is the product.** You are building an agent that does a job, such as triaging tickets.
- **Track B: the agent is the developer.** A coding agent such as Claude Code writes ordinary software, and the development pipeline has to control its actions and verify its output.

There is no single universally adopted ADLC phase model. IBM and Salesforce publish approaches with different phase names and emphases. The six phases below are AGPE's working version, applicable to both tracks. They complement the software development lifecycle (SDLC) with controls for probabilistic behavior, human authority and continuous evaluation, not a mandatory approval process for every task.

### Two ADLC tracks: practical examples

| ADLC phase | Track A — Agent as product (support-ticket triage agent) | Track B — Agent as developer (Claude Code improving an API endpoint) |
|---|---|---|
| Define | Classify incoming tickets accurately; escalate uncertain or sensitive cases. | Improve error handling for one API endpoint without breaking its contract. |
| Design | Specify classification rules, permitted ticket access and escalation conditions. | Identify affected files, existing tests, allowed edits and acceptance criteria. |
| Build | Assemble the classification prompt, model, ticket retrieval and approved routing tools. | Allow the coding agent to edit only the selected endpoint and relevant tests. |
| Evaluate | Test representative tickets repeatedly where outputs vary; verify routing and escalation behavior against expected results. | Run applicable unit and integration tests; inspect the diff for regressions and unauthorized changes. |
| Deploy | Release the agent to a constrained environment with approved permissions and rollback. | Review and release the software change only through the project's authorized merge/deployment process. |
| Operate | Monitor classification accuracy, incorrect routing and unhandled cases; turn observed failures into regression tests. | Monitor endpoint errors after release; feed regressions into a new scoped development task. |

In Track A, ADLC governs the AI agent's behavior as the deliverable. In Track B, it governs how an AI assistant develops and verifies the software deliverable. These are illustrative examples, not evidence of an implemented or executed AGPE system.

### Why a normal SDLC is not enough

| Traditional software | AI agent | What ADLC does about it |
|---|---|---|
| Output is often deterministic for fixed inputs and state. | Output may vary for equivalent inputs. | Repeat applicable evaluation scenarios and report the pass rate, sample size and any critical failures. |
| Behavior is primarily shaped by application logic and configuration. | Behavior also depends on prompts, models, tools and data. | Record and version the relevant code, prompts, model/configuration, tool definitions and data references together for each release. |
| Failures may surface as errors or incorrect results. | Agents may produce incorrect results while sounding confident. | Verify actual results and effects rather than relying on success claims. |
| Actions follow programmed control flow. | Agents may select actions dynamically. | Enforce least-privilege permissions and require human approval for consequential actions when applicable. |
| Behavior can change with deployments, dependencies or inputs. | Agent behavior can also drift when models, tools or inputs change. | Monitor outcomes and re-evaluate after release and material changes. |

### The lifecycle

```mermaid
flowchart LR
    P1[1. Define] --> P2[2. Design]
    P2 --> P3[3. Build]
    P3 --> P4[4. Evaluate]
    P4 -->|Fails gate| P3
    P4 -->|Passes gate| P5[5. Deploy]
    P5 --> P6[6. Operate]
    P6 -->|Failure becomes a new test| P4
    P6 -->|Need has changed| P1
```

| Stage | Practical outcome | Relevant AGPE roles |
|---|---|---|
| Define | Goal, scope, allowed actions and measurable acceptance criteria. | Planner, Research, Human Controller |
| Design | Minimal architecture, tool boundaries, risk controls and evaluation approach. | Planner, Critic, Risk, Governance |
| Build | Versioned agent instructions, model configuration and authorized tool integration. | Executor, Governance |
| Evaluate | Evidence-backed acceptance checks, representative scenarios, repeated probabilistic tests where needed and regression results. Critical safety failures block release regardless of aggregate pass rate. | Verification, Critic, Risk |
| Deploy | Authorized release with appropriate permissions, monitoring and rollback capability. A passing evaluation does not by itself grant deployment authorization. | Governance, Executor, Human Controller |
| Operate | Observe performance, capture failures as regression tests, propose improvements and return to the affected lifecycle stage. | Verification, Learning, Risk, Human Controller |

The nine roles are used as needed, not as nine mandatory agents or separate approval steps. Changes to the model, prompts, tools or data may require targeted re-evaluation. Keep deterministic actions and enforcement in reliable software where needed rather than relying on model judgment. Existing project-specific gates remain binding; this general lifecycle does not authorize AGPE implementation, deployment or runtime operations.

### References

- IBM, [What is the agent development lifecycle (ADLC)?](https://www.ibm.com/think/topics/agent-development-lifecycle-adlc)
- Salesforce, [Applied AI: Why Building AI Agents Requires a New Playbook](https://www.salesforce.com/in/news/stories/applied-ai-building-agents-playbook/)

These prompts are advisory instructions, not deterministic enforcement. To use them on another project, retain that project's actual authorizations, tool permissions, safety controls and data boundaries. AGPE's detailed engineering contracts and current implementation hold stay in [owner authorization](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/planning/OWNER_AUTHORIZATION.md). No runtime, risk-deferral activation, or pilot work is authorized here.
