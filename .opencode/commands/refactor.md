---
description: Behavior-preserving refactor - characterization tests first, then small verified steps (with approval gate)
agent: orchestrator
subagent: false
---

Mode: **refactor** (full pipeline, behavior-preserving).

Refactoring goal:
$ARGUMENTS

Specifics for refactors:
- Behavior, public interfaces, file formats and ABI stay unchanged unless the goal says otherwise.
- The plan starts with **characterization tests** that pin the current behavior (test-engineer WP), then refactor steps small enough that each builds and passes the tests.
- Reviewers check explicitly for behavior changes.
- Stop at the approval gate and wait for my explicit approval.
