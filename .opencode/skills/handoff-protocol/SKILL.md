---
name: Handoff protocol
description: Mandatory artifact formats and rules for the C++ agent team (brief, research, plan, impl, review, tests, status) under .agents-work/<task-id>/. Load at the start of every team task.
---

# Handoff protocol

Subagents share no memory. **Files are the only channel.** Every agent reads its inputs by path, writes exactly its own artifact(s), and returns a short summary.

## Rules
1. Task directory: `.agents-work/<yyyymmdd>-<slug>/`. It is git-ignored and never committed.
2. Write only the artifact(s) named in your launch prompt. Never edit another agent's artifact. Exception: the architect revises `plan.md`, and the orchestrator owns `brief.md` and `status.md`.
3. Evidence over assertion: cite `path:line`. Claims about builds or tests must cite a log file under `logs/`.
4. Return value to the orchestrator: **at most 15 lines**: status, key results, risks, decisions needed. The details live in the artifact.
5. Language: concise English, Markdown, no filler.
6. Long tool output (build logs, test output) goes to `logs/<name>.log`. Search it with `rg`. Don't paste it.

## Directory layout
```
.agents-work/<task-id>/
  brief.md              orchestrator
  status.md             orchestrator
  research/<area>.md    scouts
  plan.md               architect
  impl-<wp>.md          developers (impl-fix-<n>.md for fix rounds)
  review.md             reviewer (or review-correctness.md / review-design.md)
  tests.md              test-engineer
  answer.md             orchestrator (research-only tasks)
  logs/                 build-*.log, tests*.xml, tidy-*.log
```

## Templates

### brief.md
```markdown
# Brief: <title>
- Task id: <id>   - Type: feature | bugfix | refactor | research | tests | review
## Goal
## Context from the human
## Constraints        (compat, perf, deadlines, files not to touch)
## Done criteria      (observable, testable)
## Out of scope
## Q&A log            (questions asked + answers)
```

### research/<area>.md
```markdown
# Research: <area>
## Questions I was asked
## Summary (≤10 bullets)
## Key files and types        path:line — role (vcxproj/CMake target)
## Call flow / wiring          entry point → … (message map ON_* / Qt connect)
## Ownership, lifetime, threading
## Conventions observed        naming, strings, errors, containers
## 32-bit / ABI / file-format sensitive spots
## Existing tests              project, files, how run, coverage gaps
## Risks and fragile spots     (git history evidence)
## Unknowns
## Leads outside my area
```

### plan.md
```markdown
# Plan: <title>
## Context            (1 paragraph: why, from brief)
## Approach           (what and why; 3–10 lines)
## Rejected alternatives   (1 line each + reason)
## Change list         path — change — WP
## Work packages
| WP | Goal | Files (exclusive) | Project(s) | Depends on | Parallel-safe |
|----|------|-------------------|------------|------------|---------------|
### WP-1: <name>
- Steps: …
- New files → add to <x.vcxproj> + .filters (+ QtMoc if Q_OBJECT)
- Acceptance: builds Debug|Win32 warning-free; behavior …; tests …
## API / ABI / file-format impact
## 32-bit concerns
## MFC / Qt boundary decisions
## Test strategy      unit: … | integration: … | seams needed: … | manual check: …
## Risks and mitigations
## Acceptance criteria (whole task)
## Open questions (for the human)
## Revisions           (date — what changed — why)
```

### impl-<wp>.md
```markdown
# Impl: WP-<n> — <name>
- Status: done | blocked: build | blocked: plan
## Files changed       path — summary
## What and why
## Deviations from plan (should be "none"; else reason + evidence)
## Build               config, result, new warnings: 0, log: logs/build-<wp>.log
## Tests run           command, result, log
## Notes for reviewer / test-engineer   (seams added, edge cases, risky spots)
```

### review.md
```markdown
# Review (<focus>) — verdict: approve | changes-required
| Severity | Count |   blocker / major / minor / nit
## Findings
### R1 [major] path:line — <title>
Problem: …   Why it matters: <failure scenario>   Suggested fix: …
## Checked and fine    (short list, so re-reviews can skip it)
## clang-tidy          (run? findings on changed lines)
```

### tests.md
```markdown
# Tests: <title>
## Test case design    case → test name → unit|integration
## Files               path (project)
## Results             command, runs (3x new), pass/fail, log: logs/tests.xml
## Bugs found          (evidence, failing test name)
## Seams requested     file, technique, why
## Not covered         behavior, reason
```

### status.md
```markdown
# Status: <task-id>
- Phase: intake | research | architecture | awaiting-approval | implementation | verification | fix-round-<n> | done | escalated
- Approved by human: no | yes (<date/time>, notes)
## Done
## Next
## Open questions / blockers
## Final report        (filled at the end)
```
