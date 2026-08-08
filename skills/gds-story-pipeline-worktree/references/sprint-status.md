# GDS Sprint Status Parsing Rules

Shared parsing contract for `gds-story-pipeline-worktree` and `gds-epic-pipeline-worktree`.
Both skills MUST follow these rules. Do not reimplement per skill.

## File Location

Resolve in this order, first hit wins:

1. `{implementation_artifacts}/sprint-status.yaml` — read `implementation_artifacts` from
   `_bmad/gds/config.yaml` if present
2. `_bmad-output/implementation-artifacts/sprint-status.yaml` — GDS installer default
3. `docs/sprint/sprint-status.yaml` — legacy fallback

If none exist, HALT and tell the user to run `/gds-sprint-planning` first.

## File Shape

```yaml
generated: 05-06-2-2025 21:30
project: My Awesome Game
project_key: NOKEY
tracking_system: file-system
story_location: "..."

development_status:
  epic-1: backlog
  1-1-player-controller: done
  1-2-camera-follow: ready-for-dev
  1-3-level-loader: backlog
  epic-1-retrospective: optional

  epic-2: backlog
  2-1-enemy-ai: backlog
  epic-2-retrospective: optional
```

## Key Classification

`development_status` mixes three kinds of keys. Classify before filtering:

| Kind | Pattern | Example | Treat as |
|------|---------|---------|----------|
| Epic marker | `^epic-(\d+)$` | `epic-1` | Epic status, NOT a story |
| Retrospective marker | `^epic-(\d+)-retrospective$` | `epic-1-retrospective` | Retro status, NOT a story |
| Story | `^(\d+)-(\d+)-.+$` | `1-2-camera-follow` | Story |

**Critical:** classify with the retrospective pattern first, the epic pattern second, and the
story pattern last. Require the story pattern to start with a digit — a substring filter such
as "key contains `1-`" matches both `epic-1` and `epic-1-retrospective` and will corrupt the
story list.

## Story Status Machine

```
backlog -> ready-for-dev -> in-progress -> review -> done
```

| Status | Meaning | Pipeline treats as |
|--------|---------|--------------------|
| `backlog` | Story exists only in the epics file | incomplete |
| `ready-for-dev` | Story file created | incomplete |
| `in-progress` | Dev actively implementing | incomplete |
| `review` | Implementation done, awaiting review | incomplete |
| `done` | Story complete | complete — skip |

"Incomplete" = any status other than `done`. Both pipelines select on this.

## Epic Status Machine

| Status | Meaning |
|--------|---------|
| `backlog` | Epic not started |
| `in-progress` | At least one story underway |
| `done` | All stories in the epic are `done` |

## Retrospective Status Machine

| Status | Meaning |
|--------|---------|
| `optional` | Can be run, not required |
| `done` | Retrospective completed |

## Story ID Format

Story keys are `{EPIC}-{SEQ}-{slug}`. The **story ID** passed to GDS workflows is the full
key (e.g. `1-2-camera-follow`), not the `{EPIC}-{SEQ}` prefix. GDS workflows resolve the
story file as `{implementation_artifacts}/{story_key}.md`.

When a user supplies only `1-2`, expand it by finding the unique key with that prefix. If
zero or more than one key matches, HALT and list the candidates.

## Selection Queries

**Next incomplete story in an epic** — keep story keys whose `{EPIC}` equals the target, drop
`done`, sort by `{SEQ}` ascending, take the first.

**Smallest epic with incomplete work** — collect `{EPIC}` from every story key whose status is
not `done`, take the minimum. Epic markers and retrospective markers never contribute.

## Writes

Both pipelines write status back. Rules:

- Never regress a status — a `done` story is never moved back
- Update the story key and, when every story in an epic reaches `done`, the `epic-N` marker
- Set `epic-N-retrospective: done` only after `/gds-retrospective` completes successfully
- Preserve comments, key order, and the header block — edit in place, do not regenerate
