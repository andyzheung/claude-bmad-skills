# Claude BMAD Skills

Claude Code Skills collection for BMAD (Breakthrough Method of Agile AI Driven Development) methodology.

[中文文档](README_CN.md)

## Installation

### Option 1: Claude Code Plugin Marketplace (Recommended)

```bash
/plugin marketplace add terryso/claude-bmad-skills
/plugin install bmad-skills
```

### Option 2: npx skills

```bash
npx skills add terryso/claude-bmad-skills
```

### Option 3: Git Submodule

```bash
git submodule add https://github.com/terryso/claude-bmad-skills.git .agents/bmad-skills
```

### Option 4: Clone & Copy

```bash
git clone https://github.com/terryso/claude-bmad-skills.git
cp -r claude-bmad-skills/skills/* ~/.claude/skills/
```

## Available Skills

### Skill Overview

| Skill | BMAD Module | Execution Mode | Pipeline | Isolation |
|-------|-------------|---------------|----------|-----------|
| bmad-story-pipeline | BMM | Subagent | Configurable | None |
| bmad-story-pipeline-worktree | BMM | Subagent | Configurable | Worktree |
| bmad-epic-pipeline-worktree | BMM | Batch | Configurable | Worktree |
| gds-story-pipeline-worktree | GDS | Subagent | Configurable | Worktree |
| gds-epic-pipeline-worktree | GDS | Batch | Configurable | Worktree |

> 💡 **Recommended**: Use `bmad-story-pipeline` or `bmad-story-pipeline-worktree` for configurable workflow.
>
> 🎮 **Game projects**: Use the `gds-*` skills. They drive the
> [BMad Game Dev Studio](https://github.com/bmad-code-org/bmad-module-game-dev-studio)
> module's `/gds-*` workflows. GDS and BMM are parallel modules — do not mix their commands.

---

### bmad-story-pipeline

Run configurable BMAD pipeline for story delivery using subagent.

```bash
/bmad-story-pipeline 1-1
# Or omit argument to auto-select
/bmad-story-pipeline
```

**Features:**
- Configurable workflow via `references/workflow-steps.md`
- Each step runs in isolated subagent (fresh context)
- Customizable pipeline steps

**Default pipeline:**
1. Create user story
2. Generate ATDD tests
3. Development
4. Code review
5. Trace test coverage

---

### bmad-story-pipeline-worktree

Run configurable BMAD pipeline in isolated worktree, merge only after tests pass.

```bash
/bmad-story-pipeline-worktree 1-1
# Or omit argument to auto-select
/bmad-story-pipeline-worktree
```

**Features:**
- All features of `bmad-story-pipeline`
- Plus worktree isolation
- Conditional merge (tests pass + no HIGH/MEDIUM issues)

**Difference from bmad-story-pipeline:**
| Feature | pipeline | pipeline-worktree |
|---------|----------|-------------------|
| Working method | Current branch | Isolated worktree |
| Code isolation | None | Complete isolation |
| Merge condition | None enforced | Tests pass + fixes complete |
| Safety level | Medium | High |

---

### bmad-epic-pipeline-worktree

Deliver entire Epic using configurable pipeline in isolated worktrees.

```bash
/bmad-epic-pipeline-worktree 3
# Or omit argument to auto-select
/bmad-epic-pipeline-worktree
```

**Features:**
- Uses `bmad-story-pipeline-worktree` for each story
- Configurable pipeline via workflow-steps.md
- Worktree isolation per story

**Execution logic:**
1. Collect all incomplete stories under Epic
2. Sort by Story number ascending
3. Call `/bmad-story-pipeline-worktree` for each story sequentially
4. Next story starts only after previous completes
5. If any fails, stop and preserve state

**Use cases:**
- Batch deliver entire Epic
- Automate multi-story sequential development
- Ensure each story passes tests independently

---

### gds-story-pipeline-worktree

Run a configurable **BMad Game Dev Studio** pipeline for one story in an isolated worktree.

```bash
/gds-story-pipeline-worktree 1-2-camera-follow
/gds-story-pipeline-worktree 1-2      # prefix, expanded when unique
/gds-story-pipeline-worktree          # auto-select
```

**Default pipeline:**
1. `/gds-create-story`
2. `/gds-test-design`
3. `/gds-dev-story`
4. `/gds-code-review`
5. `/gds-test-review`

**Features:**
- Worktree isolation, branch `feature/gds-story-{KEY}` (module-prefixed to avoid colliding
  with the BMM pipeline)
- Autonomous decision rules constrain what subagents decide on your behalf
- Every autonomous decision is reported in the final delivery report

---

### gds-epic-pipeline-worktree

Deliver an entire GDS Epic, with readiness pre-flight and retrospective post-flight.

```bash
/gds-epic-pipeline-worktree 3
/gds-epic-pipeline-worktree           # auto-select
```

**Execution logic:**
1. `/gds-check-implementation-readiness` — stop if the epic's design docs have gaps
2. Collect incomplete stories, mark the epic `in-progress`
3. Run `/gds-story-pipeline-worktree` for each, sequentially
4. Mark the epic `done`
5. `/gds-retrospective` — mark the retrospective `done`

Steps 1 and 5 are configurable in `references/epic-steps.md`.

📖 Full documentation: [ref-doc/gds-pipeline-skills/](ref-doc/gds-pipeline-skills/README.md)

---

## Directory Structure

```
claude-bmad-skills/
├── README.md
├── README_CN.md
├── LICENSE
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── ref-doc/
│   └── gds-pipeline-skills/
│       ├── README.md
│       ├── usage-guide.md
│       ├── authoring-guide.md
│       └── gds-workflow-map.md
└── skills/
    ├── bmad-story-pipeline/
    │   ├── SKILL.md
    │   └── references/workflow-steps.md
    ├── bmad-story-pipeline-worktree/
    │   ├── SKILL.md
    │   └── references/workflow-steps.md
    ├── bmad-epic-pipeline-worktree/
    │   └── SKILL.md
    ├── gds-story-pipeline-worktree/
    │   ├── SKILL.md
    │   └── references/
    │       ├── workflow-steps.md
    │       └── sprint-status.md
    └── gds-epic-pipeline-worktree/
        ├── SKILL.md
        └── references/epic-steps.md
```

## Choosing the Right Skill

**First, pick the module.** BMAD v6 is modular and each module has its own command prefix.
Game projects using BMad Game Dev Studio need the `gds-*` skills; everything else uses the
`bmad-*` skills. The two are parallel, not layered.

**BMM projects — single story:**
- 🌟 **Recommended**: `bmad-story-pipeline` or `bmad-story-pipeline-worktree`
- Need worktree isolation? → `bmad-story-pipeline-worktree`

**BMM projects — entire Epic:**
- 🌟 **Recommended**: `bmad-epic-pipeline-worktree`

**GDS (game) projects:**
- Single story → `gds-story-pipeline-worktree`
- Entire Epic → `gds-epic-pipeline-worktree`

## Contributing

Issues and Pull Requests welcome to add new BMAD skills.

## License

MIT
