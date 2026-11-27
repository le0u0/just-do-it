# Cursor

Map each tier to Cursor's model and effort:

| Tier | Model |
| --- | --- |
| `standard` | Composer (selectable picker variant) |
| `deep` | `grok (xhigh)` |

| Spawn & model | Collect results | Cleanup |
| --- | --- | --- |
| Task tool, `generalPurpose`, fresh context. Pass the selectable Task model ID and the assigned root. | Foreground Task result. Resume an implementation worker by its returned agent ID. | — |

## Dispatch

- Launch a foreground subagent with the Task tool. Set `subagent_type` to `generalPurpose` when the tool asks for a type. Omit `resume` so the worker starts fresh. Keep one implementation worker by passing its returned agent ID on later steps of that pipeline. Do not resume review or Brainstorm workers.
- Resolve `model` from the active Task allow list for the tier, using the current model family and variant in the table. A user-requested model and effort replaces the tier when selectable.
- Before launching Fetch for a new code review pass, confirm the Task allow list offers the resolved Standard and Deep IDs together.
- If a required model, effort, or fresh context is unavailable, report the blocker. Ask before substituting.
- Put the assigned absolute root and branch in the prompt. For an implementation pipeline, use that worktree as the working directory for every repository command, with Cursor Task isolation disabled. Verify root and branch before edits or tests. Report a dispatch blocker if the worker cannot access the assigned worktree.
- Wait for the foreground result before dependent work. No separate cleanup call.
