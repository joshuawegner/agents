---
description: Resume an interrupted team task from its .agents-work/<task-id>/status.md
agent: orchestrator
subagent: false
---

Mode: **resume**.

Task id: $ARGUMENTS
(If empty: list the task directories under `.agents-work/` with their phase from `status.md` and ask which one to resume.)

Read `brief.md`, `status.md` and the latest artifacts, summarize the state to me in a few lines, and continue from the recorded phase. If the approval gate was not passed yet, (re)present the plan and wait. Check `git status` / `git diff --stat` first: if the working tree doesn't match what `status.md` says, report the discrepancy before continuing.
