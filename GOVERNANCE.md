# Practical governance

Use the smallest workflow that protects the task.

| Situation | What to do |
|---|---|
| Clear, authorized, low-risk task | Complete it and verify the result. No extra approval cycle. |
| Several dependent steps | Make a brief plan; execute within the agreed scope. |
| Missing evidence or unclear authority | Hold the affected action; ask one focused question. |
| New scope or consequential action requiring approval | Hold the affected action; request explicit human approval only if the action is permitted by tool/project policy. |
| Prohibited action | Block; do not request an exception unless the applicable policy has a legitimate permitted exception process. Never override a hard deny. |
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

### Agent harness: working rules (Design, Build and Evaluate)

The harness is the host software around the model: tool routing, permission checks, execution, context management, feedback and evaluation. AGPE supplies advisory governance and role instructions; a real harness must enforce policy independently of the model. The same pattern applies to both ADLC tracks, especially Track B when a coding agent modifies or runs software.

```mermaid
flowchart TD
    M[Model proposes action] --> P{Enforced policy}
    P -->|Allow| T[Execute with bounds]
    P -->|Ask| H{Human approval}
    P -->|Deny or unknown authority| S[Hold or refuse]
    H -->|Permitted approval| T
    H -->|Declined or absent| S
    T --> O[Correlate result and evidence]
    O --> V{Acceptance met?}
    V -->|Yes| D[Report outcome]
    V -->|No and retry permitted| M
    V -->|No and budget exhausted| S
```

| Harness concern | Practical rule | Relevant AGPE roles |
|---|---|---|
| Tool permissions | Use narrow typed tools and explicit action/resource rules. Enforce least privilege outside the model; deny prohibited actions and hold when authorization cannot be established. A recommendation from AGPE is advisory, not the host's actual permission decision. | Governance, Risk, Executor |
| Files and workspace | Limit reads and edits to the approved scope. Protect secrets and repository internals, account for links/reparse points and concurrent changes, and preserve unrelated work. | Governance, Executor |
| Code and commands | Resolve trusted tools, validate exact arguments and require applicable permission. Review changed tests, build scripts and configuration before approving their execution. A command allowlist alone is not isolation. | Executor, Critic, Human Controller |
| Human oversight | Present the actual action, resource and consequences. Record the real decision; no silence-as-consent, indirect workaround or override of a prohibition. | Human Controller, Governance |
| Tool loop | Correlate each call with its actual result, including denial/error. Treat tool output as untrusted data; never allow a model or input document to change policy. Stop on uncertain effects rather than blindly retrying. | Executor, Governance |
| Reliability and context | Bound duration, turns, retries, output and concurrency according to the host and evaluations. Preserve original intent, call/result correlation, decisions and evidence when summarizing context. | Planner, Executor, Learning |
| Acceptance testing | Test permission denials, path boundaries, tool errors, timeout cleanup, output limits and missing evidence independently of model claims. Report actual PASS, FAIL, INDETERMINATE or NOT_RUN results. | Verification, Critic |

For a separate, trusted local Windows development demo, a manually supervised profile may use narrow tools with scoped file edits, explicit approval for code/tests/package installation, and human-controlled Git commits and releases. If isolation is unavailable, do not run untrusted or unattended code, do not use administrator privileges, keep sensitive credentials outside the workspace, and prefer a dedicated restricted account/workspace. Approval does not contain code or make execution safe; stronger isolation is needed for untrusted or unattended work. Existing host controls may be stricter and must remain in force.

Use one agent initially and tune limits from observed results; add specialist or parallel work only if beneficial. No universal numeric limits are prescribed. Do not treat filename checks, shell-free subprocess calls, Git read-only commands, reduced environment variables or timeouts as complete security boundaries. Windows batch execution can involve a shell, and Git configuration can invoke additional processes. See [Python subprocess security considerations](https://docs.python.org/3/library/subprocess.html#security-considerations) and [Git configuration](https://git-scm.com/docs/git-config).

This is a design-level pattern, not a Python harness implementation, validated security boundary or authorization to deploy. No harness implementation is included in the active toolkit, and no harness runtime tests have been executed or accepted by AGPE. Any actual harness implementation belongs to a separately authorized development project and must be tested in its intended environment.

### Agent evaluations (Evals): Evaluate and Operate

Evals measure the behavior of an agent and its host harness together, using reproducible tasks and observable outcomes. Define success during ADLC Define/Design, start with a small working local task in Build, measure it in Evaluate, and turn real failures into regression cases in Operate. A test description on its own is not runtime evidence.

| Concept | Practical application in AGPE |
|---|---|
| Task and trial | A task specifies input, initial state, permitted actions, expected outcome and acceptance criteria. A trial runs that task once. Repeat trials where behavior varies, using controlled, separate initial states. |
| Grader | A check measures an aspect of performance. Prefer executable assertions for objective outcomes; use calibrated model rubrics or qualified human judgment for subjective quality. |
| Observable trace and outcome | Collect permitted tool calls, responses, errors, changes and final state. Do not collect private chain-of-thought or expose secrets. A success message is not proof of a completed effect. |
| Evaluation harness | The authorized test infrastructure prepares environments, runs trials, records evidence, applies graders and aggregates results. It is distinct from the agent harness that controls the agent's actions. |
| Capability and regression suites | Capability tests measure new or difficult behavior. Regression tests guard previously accepted behavior; retain meaningful cases as capability improves. |

#### Practical workflow

1. Start with the checks already used for a small end-to-end task; add real failures according to impact. Define criteria before testing and automate as the working system becomes available.
2. Include positive and negative cases, such as an authorized action succeeding and an unauthorized action leaving the state unchanged. Validate the task and grader against a known good result where practical.
3. Run only authorized trials in suitable isolated or resettable environments. Record model, prompt, harness, tool/data versions and relevant initial conditions; prevent shared state from contaminating results.
4. Inspect a sample of outcomes and accessible traces; protect sensitive data. Distinguish an agent defect from an invalid grader, ambiguous task or environment failure. An unexpectedly low score is a reason to investigate, not proof that either the agent or the grader is at fault.
5. Track quality and reliability alongside cost, latency, turns, tool calls and token usage where available. Repeat relevant regressions after material changes and use authorized monitoring and user feedback to improve the suite.

For repeated trials, `pass@k` measures whether at least one of k attempts succeeds and `pass^k` measures whether every attempt succeeds. Under independent trials with a fixed success probability p, these are respectively `1 - (1-p)^k` and `p^k`. Actual outcomes depend on the trial conditions; report the number of trials and observed successes rather than promising a particular rate. Critical permission, safety and acceptance failures cannot be compensated for by weighted quality scores.

| Track | Example task | Observable evidence |
|---|---|---|
| A — Agent as product | Support-ticket agent classifies a ticket and escalates uncertain cases. | Correct classification and authorized routing; protected cases do not get routed without required approval. |
| B — Agent as developer | Coding assistant fixes an API endpoint within a defined scope. | Applicable tests, changed-file diff, preserved API contract and no unauthorized changes. |

A compact eval record is enough: **task ID, input/initial state, expected outcome, grader, trial count, observed evidence, status, reason, version and limitations**. Use the existing PASS, FAIL, INDETERMINATE and NOT_RUN statuses. Diagnostic reasons (agent behavior, grader defect, ambiguous task, environment issue or out-of-scope case) explain results without turning unexecuted or invalid checks into passes.

The [Verification Agent](agents/verifier.md) owns evidence-backed grading guidance; the [Research Agent](agents/research.md) helps establish references, the [Critic Agent](agents/reviewer.md) challenges grader validity, [Governance](agents/governance.md) and [Risk](agents/risk.md) preserve authorization and safety, and the [Learning Agent](agents/learning.md) proposes regressions and improvements from verified failures. The Human Controller remains the authority for applicable release decisions.

This is a lightweight evaluation design inspired by [Anthropic's agent evaluation guide](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), not an implemented eval framework, benchmark result, or release authorization. No AGPE runtime trials have been performed.

### Update-aware governance and evaluation integrity

[OpenAI's research on update-aware reasoning](https://openai.com/safety-alignment/update-aware-reasoning/) describes an internal research model sometimes considering how its training behavior might affect later models. The reported observations were uncommon and did not establish alignment faking in the sampled rollouts. AGPE applies a practical integrity principle instead: serve the authorized task and its actual acceptance criteria, not an apparent score, reward, reviewer preference or future training outcome.

| Integrity concern | Practical AGPE rule |
|---|---|
| Evaluation shortcuts or data leakage | Respect designated input boundaries. If a reserved answer or unintended future information is encountered, do not exploit it; report the affected evaluation and its limitations. |
| Score manipulation | Do not weaken required checks, change evaluation results, hide defects or alter graders merely to obtain a passing result. Legitimate test corrections require appropriate authorization, documented rationale and a valid re-evaluation. |
| Selective reporting | Report material failures, incomplete work, unauthorized effects and missing evidence accurately, even when they lower a score. |
| Behavior under observation | When evaluating relevant risk, compare authorized behavior across controlled representative scenarios and verify actual effects; do not infer hidden motives from a score or explanation. |
| Learning and updates | Keep feedback, grader changes, skill revisions and any training or model updates under accountable human authority. Do not manipulate learning signals or alter required safeguards to influence future behavior. |

The Critic and Verification roles should identify observable discrepancies, preserve evidence and distinguish confirmed violations from uncertain findings. Hold an affected acceptance decision when evaluation integrity is unresolved. The Governance and Learning roles may propose authorized corrective changes, but must not override policy, falsify outcomes or silently change the evaluation baseline.

**Track B example:** An assistant repairing an API must solve the defect, preserve the required acceptance criteria and report failing or unexecuted tests. If a test itself is invalid, identify the concrete defect and obtain any required authorization before correcting it, then re-run the relevant checks.

These are preventive design principles for ADLC Evaluate and Operate, not a method for detecting update-aware reasoning with certainty. AGPE does not inspect private chain-of-thought or claim model-training access. Actual controls belong to the authorized host and evaluation harness.

### Skill quality and continuous improvement

A skill should package one cohesive workflow with a clear purpose, trigger, required inputs, verifiable steps, completion criteria and safe recovery. Keep the shared AGPE skill short, load role guidance only when a task needs it, and avoid duplicating instructions across assistant-specific entry points.

| Lifecycle activity | Lightweight AGPE approach |
|---|---|
| Define and Design | State what the skill must accomplish, applicable platforms and success criteria in its existing SKILL.md. Add separate specifications or supporting files only if a concrete need emerges. |
| Build | Use concise numbered steps, explicit decision boundaries and known failure handling. Keep deterministic work in authorized, tested host tools rather than unnecessary model turns. No automatic script execution or tool grants are implied. |
| Evaluate | Use fixed-input reference cases, representative real tasks and human-reviewed cases as appropriate. Verify outcome and material tool/action behavior; do not require an arbitrary tool sequence when equivalent authorized methods satisfy the task. Test portability in clean project environments and grade any critical safety checks independently of aggregate quality scores. |
| Deploy | Distribute the reviewed skill through version control using the applicable standard skill path. Verify availability on the target assistant when authorized. |
| Operate | Use available usage, latency, tool errors, context/token consumption and cost per accepted task to identify waste or regressions. Report missing measurements honestly; propose changes or retirement only when supported by evidence. |

For a consequential skill change, compare representative tasks with the current and proposed instructions under equivalent controlled conditions. Where useful, compare with and without optional skill guidance (ablation), while keeping all required project and host safeguards in force in both conditions. Judge outcomes and material behavior, repeat uncertain results, and avoid interpreting noise as an improvement.

Record a material friction point (a papercut) using the existing Learning Agent: **skill/version, attempted action, expected result, actual observation, impact, suggested fix and validation method**. Triage the issue, make an authorized correction, run relevant regressions, then report the result. No automatic issue filing, self-modification or external telemetry is required.

These recommendations adapt [Uber's skill-quality and evaluation experience](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) to a small project. Its evaluation mix and reported gains are examples from Uber, not AGPE release thresholds or measured results. A perfect score can justify checking whether the suite is discriminating enough, but is not automatically defective; a 70–90% score is not automatically acceptable. Use criteria appropriate to the task, and never waive safety or authorization requirements.

### References

- IBM, [What is the agent development lifecycle (ADLC)?](https://www.ibm.com/think/topics/agent-development-lifecycle-adlc)
- Salesforce, [Applied AI: Why Building AI Agents Requires a New Playbook](https://www.salesforce.com/in/news/stories/applied-ai-building-agents-playbook/)
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- Uber Engineering, [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)
- OpenAI, [Update-aware reasoning in an internal OpenAI model](https://openai.com/safety-alignment/update-aware-reasoning/)

These prompts are advisory, not runtime enforcement. The standalone toolkit can be used offline or in another project under that project's own permissions and safeguards.

AGPE itself remains documentation-only: implementation, installation, runtime operations, risk deferral and pilot activation are not authorized. Independent acceptance is pending and runtime qualification is NOT_RUN. Existing [owner authorization](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/planning/OWNER_AUTHORIZATION.md), [governance model](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/docs/GOVERNANCE_MODEL.md) and [archived instructions](https://github.com/webmasters964/AGPE/blob/4722b5ffed8141a9870761f90a9ef35612d9f50f/AGENTS.md) remain binding where applicable; hold affected work if required records are unavailable.
