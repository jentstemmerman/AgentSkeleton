---
name: git
description: Delegate Git operations to the project's custom git subagent.
---

Use Codex's native subagent spawning tool to start a separate thread with the
custom agent type `git` from `.codex/agents/git.toml`. Select the type
by name and let Codex load its configuration.

Forward the request following `$git` and the relevant project context,
including the target branch, paths, remote, and authorized operation when relevant.
Wait for the subagent to finish and relay its findings or implementation
results, including any blockers or verification gaps it reports.

If spawning this custom type is unavailable or fails, report the blocker.
Do not substitute a generic agent or perform the role in the main thread.
