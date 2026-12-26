---
name: agpe
description: Run a user-requested task with AGPE planning, evidence, oversight, controlled execution, and verification.
argument-hint: "[task and scope]"
disable-model-invocation: true
---

# AGPE for Claude Code

Task: $ARGUMENTS

The AGPE checkout root is three directories above `${CLAUDE_SKILL_DIR}` when this entry point is in its original location. Read the shared `.agents/skills/agpe/SKILL.md` from that checkout and follow its workflow using the task above. Use the relevant existing AGPE role files as directed there.

If the shared skill is missing, ask for the AGPE checkout location. Do not assume approval or bypass Claude Code's actual permissions. Keep the active project's own instructions and safety constraints in force.
