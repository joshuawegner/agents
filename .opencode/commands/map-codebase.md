---
description: Create or refresh docs/agents/codebase-map.md - the shared orientation map every agent loads
agent: orchestrator
subagent: false
---

Mode: **map-codebase**.

Focus / notes (optional): $ARGUMENTS

1. Get the overall structure yourself, cheaply: solution file(s) and their projects (`rg "^Project\(" -g "*.sln"`), top-level directories, CMake dependencies, test projects.
2. Partition the projects into 3-6 slices of similar size. Launch one `scout` per slice **in mapping mode** (skill `legacy-codebase-research`, section 6), each writing `research/map-<slice>.md`. One extra scout covers cross-cutting conventions: PCH, strings, errors, logging, threading, settings, the MFC↔Qt bridge, test mains.
3. Merge the results into `docs/agents/codebase-map.md` (under ~400 lines; it is loaded into every agent's context): overview, module table, entry points, conventions, MFC↔Qt bridge, build/test facts, fragile areas, glossary. Include a "Last updated: <date>, commit <sha>" line.
4. List the `<FILL_ME>` values in AGENTS.md that you could now fill in, with your proposed values. Don't edit AGENTS.md yourself.
