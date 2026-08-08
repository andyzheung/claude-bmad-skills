# GDS Story Pipeline Workflow Steps

Pipeline configuration for `gds-story-pipeline-worktree`. Edit this file to customize the
pipeline — add, remove, reorder, or re-point steps.

## How Unattended Execution Actually Works

Read this before changing anything. The mechanism is not obvious.

GDS production workflows contain hard interaction points. `gds-code-review`'s
`steps/step-04-present.md` says, four separate times:

> **HALT** — I am waiting for your numbered choice. Reply with only the number. Do not
> proceed until you select an option.

The pipeline still runs unattended because **every step executes inside a Task subagent, and
a subagent has no channel to a human.** When a HALT menu is reached, the subagent cannot
wait — it picks an option and continues. Automation is a consequence of context isolation,
not of any flag.

Two things follow:

1. **There is no `yolo` parameter.** BMM accepted one in the v5 era; the current
   BMAD-METHOD source has zero occurrences of it, and GDS never had it. Appending `yolo` to
   a command does nothing. Do not add it back.
2. **The subagent is making product decisions on your behalf.** The rules below constrain
   those decisions, and the mandatory report makes them visible after the fact.

## Autonomous Decision Rules

Every step's prompt carries these rules. They are what the subagent applies when it hits a
menu it cannot escalate.

| Situation | Decision |
|-----------|----------|
| Review finds CRITICAL or HIGH severity | Fix in place, re-run the affected tests |
| Review finds MEDIUM severity | Fix in place |
| Review finds LOW severity | Append to `{implementation_artifacts}/{STORY_ID}-backlog.md`, do not fix |
| A required document is missing | Report as a blocker, do not invent content |
| A menu offers "proceed" vs "stop" and no rule applies | Choose the more conservative option |
| Ambiguity the rules do not cover | Return `status: blocked` with a one-sentence reason |

Never guess at game design intent. A missing mechanic, unclear acceptance criterion, or
absent asset is a blocker, not something to fill in.

## Mandatory Prompt Suffix

Append this verbatim to every step's Task prompt:

```
AUTONOMY CONTRACT
You are invoked by an automated pipeline. There is no human in this session.
Do not ask questions. When a workflow presents a numbered menu or a HALT gate,
apply the Autonomous Decision Rules from references/workflow-steps.md and continue.

Your return value MUST end with this block:

  status: complete | partial | blocked
  reason: <one sentence, required when status is not complete>
  autonomous_decisions:
    - gate: <what the workflow asked>
      options: <what it offered>
      chose: <what you picked>
      because: <your reasoning>
  (empty list if you made none)
```

The parent pipeline collects every `autonomous_decisions` block and prints them in the final
delivery report. A step that returns an empty list is fine; a step that omits the block is a
failure — re-run it once, then treat as blocked.

## Pipeline Steps

Execute in order. `{STORY_ID}` is the full sprint-status key (e.g. `1-2-camera-follow`).

### Step 1: Create Story

- Command: `/gds-create-story {STORY_ID}`
- Description: Build the story file with full context pulled from GDD, epics, architecture, UX
- Expects: sprint-status `backlog` -> `ready-for-dev`
- Return: story key, title, created file paths

### Step 2: Test Design

- Command: `/gds-test-design {STORY_ID}`
- Description: Design test scenarios covering the story's acceptance criteria (red phase)
- Expects: no status change
- Return: scenario list, test plan file path

### Step 3: Dev Story

- Command: `/gds-dev-story {STORY_ID}`
- Description: Implement the story until all tasks and acceptance criteria pass (green phase)
- Expects: sprint-status `ready-for-dev` -> `in-progress` -> `review`
- Return: modified files, change summary, test results

### Step 4: Code Review

- Command: `/gds-code-review {STORY_ID}`
- Description: Clean-context adversarial review
- Expects: no status change
- Return: verdict (pass / needs-fix), findings by severity, what was fixed vs deferred

### Step 5: Test Review

- Command: `/gds-test-review {STORY_ID}`
- Description: Test quality and coverage assessment, quality gate decision
- Expects: no status change
- Return: coverage figure, gate decision, gaps

## Post-Pipeline

Handled by the skill, not configurable here:

1. sprint-status.yaml: story -> `done`
2. Story document: `Status: done`, all tasks checked
3. Both writes happen inside the worktree, before the merge, so they land in the merge commit

## Merge Conditions

All must hold, or the worktree is preserved for manual handling:

- Every step returned `status: complete`
- No unfixed CRITICAL or HIGH findings
- Tests pass

## Customization

Common edits:

- **Add executable tests** — insert `/gds-test-automate {STORY_ID}` between steps 2 and 3
- **Add a performance gate** — insert `/gds-performance-test {STORY_ID}` before step 5
  (needs a runnable engine build; expensive per story)
- **Drop review** — remove step 4 and relax the merge conditions accordingly
- **Change decision rules** — edit the table above; it is the single source the prompt suffix
  points at

When you add a step, give it an expected status transition. The skill uses these to detect a
workflow that silently did nothing.
