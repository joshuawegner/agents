---
description: Review existing changes (working tree or a git range) with the reviewer agent(s), no fixes
agent: orchestrator
subagent: false
---

Mode: **review** (no code changes).

Scope: $ARGUMENTS
(If empty: the uncommitted working-tree changes. Otherwise a git range or commit, e.g. `main..HEAD` or `abc123`.)

Create a task directory, write a short `brief.md` describing the scope, and launch the reviewer. For larger diffs (> ~400 changed lines or > 10 files), launch two reviewers: focus `correctness` and focus `design`. Report the consolidated findings to me ranked by severity. Don't start fixes unless I ask.
