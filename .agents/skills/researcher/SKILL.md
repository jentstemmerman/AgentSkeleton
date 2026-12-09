---
name: researcher
description: Explicitly delegate a request to the project's custom researcher subagent.
---

Use Codex's native subagent spawning tool to start a separate thread with the
custom agent type `researcher` from `.codex/agents/researcher.toml`. Select the type
by name and let Codex load its configuration.

Forward the request following `$researcher` and the relevant project context,
including applicable constraints, decisions, files, and acceptance criteria.
Wait for the subagent to finish and relay its findings or implementation
results, including any blockers or verification gaps it reports.

If spawning this custom type is unavailable or fails, report the blocker.
Do not substitute a generic agent or perform the role in the main thread.
