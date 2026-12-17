---
description: Add GoogleTest unit/integration tests for existing code (scout + test-engineer; approval only if production seams are needed)
agent: orchestrator
subagent: false
---

Mode: **add-tests**.

Target (class, function, file or module):
$ARGUMENTS

Steps: brief → one or two scouts on the target and its existing tests → test-engineer writes `tests.md` + tests and runs them → reviewer reviews the tests (focus: do they test real behavior, are they deterministic).
If the test-engineer requests **seams in production code**, present them to me as a mini-plan and wait for approval before a developer implements them.
