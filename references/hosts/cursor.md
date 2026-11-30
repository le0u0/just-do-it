# Cursor

Map each tier to Cursor's model and effort:

| Tier | Model |
| --- | --- |
| `standard` | Composer (selectable picker variant) |
| `deep` | Grok at `xhigh`, then `medium` |

| Spawn & model | Collect results | Cleanup |
| --- | --- | --- |
| Task tool, `generalPurpose`, fresh context. Pass the selectable Task model ID and the assigned root. | Foreground Task result. Resume an implementation worker by its returned agent ID. | — |

## Dispatch

- Resolve `model` from the active Task allow list. For a default tier, use the first selectable variant in the table and announce the actual model and effort. For an explicit user override, require the requested model and effort.
- Before launching Fetch for a new code review pass, confirm the Task allow list offers the resolved Standard and Deep IDs together.
- If a required model, effort, or fresh context is unavailable, report the blocker. Ask before substituting.
- Put the assigned absolute root and branch in the prompt. For an implementation pipeline, use that worktree as the working directory for every repository command, with Cursor Task isolation disabled. Verify root and branch before edits or tests. Report a dispatch blocker if the worker cannot access the assigned worktree.
- Launch a foreground subagent with the Task tool. Set `subagent_type` to `generalPurpose` when the tool asks for a type. Omit `resume` so the worker starts fresh. Keep one implementation worker by passing its returned agent ID on later steps of that pipeline. Do not resume review or Brainstorm workers.
- Wait for the foreground result before dependent work. No separate cleanup call.
