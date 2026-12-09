---
name: tester
description: Explicitly delegate a request to the project's custom tester subagent.
---

Use Codex's native subagent spawning tool to start a separate thread with the
custom agent type `tester` from `.codex/agents/tester.toml`. Select the type
by name and let Codex load its configuration.

Forward the request following `$tester` and the relevant project context,
including applicable constraints, decisions, files, and acceptance criteria.
Wait for the subagent to finish and relay its findings or implementation
results, including any blockers or verification gaps it reports.

If spawning this custom type is unavailable or fails, report the blocker.
Do not substitute a generic agent or perform the role in the main thread.
