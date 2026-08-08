# GDS Epic Pipeline — Epic-Level Steps

Configuration for the steps that wrap the per-story loop in `gds-epic-pipeline-worktree`.
Per-story pipeline configuration lives in
`gds-story-pipeline-worktree/references/workflow-steps.md`.

Both steps run through Task subagents and carry the same AUTONOMY CONTRACT as story steps.

---

## Pre-Flight: Implementation Readiness

```
enabled: true
command: /gds-check-implementation-readiness {EPIC_NUM}
on_fail: stop
```

Validates that the GDD, epics file, architecture, and UX docs actually cover this epic before
any code is written. Catches "the epic references a mechanic nobody designed" at the cheapest
possible moment.

**Known caveat.** This workflow's own SKILL.md says:

> ⏸️ **ALWAYS** halt at menus and wait for user input

Inside a Task subagent that halt cannot reach you, so the subagent answers its own menus.
For document-discovery menus ("which of these 3 files is the GDD?") that is usually fine. For
the final readiness verdict it is a judgment call being made without you.

If you want a human to own that verdict, set `enabled: false` here and run
`/gds-check-implementation-readiness` yourself once before starting the epic. That is the
only step in either pipeline where the autonomous answer is hard to predict.

**`on_fail` options:**

| Value | Behavior |
|-------|----------|
| `stop` | Report the gaps and exit without touching any story (default) |
| `warn` | Print the gaps and continue into the story loop anyway |

When readiness fails, `/gds-correct-course` is the workflow that analyzes and fixes the drift.

---

## Post-Flight: Retrospective

```
enabled: true
command: /gds-retrospective {EPIC_NUM}
on_fail: warn
```

Runs after every story in the epic reaches `done`. Captures what the epic taught you before
the context is gone.

On success, set `epic-{EPIC_NUM}-retrospective: done` in `sprint-status.yaml`.

`gds-retrospective` is the one GDS workflow with an explicit `{{non_interactive}}` guard:

```
<ask if="{{non_interactive}} == false">Continue with incomplete epic? (yes/no)</ask>
```

The subagent should treat itself as non-interactive and skip that prompt.

`on_fail: warn` is deliberate — a failed retrospective must not invalidate an epic whose
stories all merged cleanly. The epic stays `done`; only the retrospective marker stays
`optional`.

---

## Story Loop

Not configurable here. The loop:

1. Sorts incomplete stories by sequence ascending
2. Runs `/gds-story-pipeline-worktree {STORY_KEY}` for each, one at a time
3. Starts story N+1 only after story N merges
4. Stops the whole epic on the first failure, preserving that story's worktree

Sequential is intentional. Game stories inside one epic routinely share scenes, prefabs, and
input maps; parallel worktrees would produce merge conflicts in binary engine assets that git
cannot resolve.

---

## Customization

- Turn a step off — `enabled: false`
- Swap in a different readiness check — change `command`
- Make readiness advisory — `on_fail: warn`
- Add your own step — copy a block above and say where it runs (pre-flight or post-flight)
