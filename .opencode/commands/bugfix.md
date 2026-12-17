---
description: Full pipeline for a bug - root-cause research, plan with a regression test first, your approval, fix, test + review
agent: orchestrator
subagent: false
---

Mode: **bugfix** (full pipeline).

Bug report:
$ARGUMENTS

Specifics for bugfixes:
- Research focuses on reproduction conditions, the failing code path and the **root cause** (not just the symptom). Scouts should check `git log`/`blame` for when the behavior was introduced.
- The plan must start with a **regression test** that fails before the fix (test-engineer WP), or the seam needed to write one.
- Prefer the smallest correct fix. Note similar patterns elsewhere as follow-ups, don't fix them.
- Stop at the approval gate and wait for my explicit approval.
