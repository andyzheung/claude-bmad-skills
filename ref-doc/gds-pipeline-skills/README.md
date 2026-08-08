# GDS Pipeline Skills 文档

面向 **BMad Game Dev Studio（GDS）** 模块的两个流水线 skill 的完整文档。

## 这两个 skill 是什么

| Skill | 作用 |
|-------|------|
| `gds-story-pipeline-worktree` | 在独立 worktree 里跑完单个 story 的 5 步流水线，通过后才合并 |
| `gds-epic-pipeline-worktree` | 串行交付整个 Epic，外加 readiness 前置与 retrospective 后置 |

两者面向 GDS 模块的 `/gds-*` 工作流，与仓库里已有的 `bmad-*` 系列（面向 BMM 模块）平行，**不可混用**。

## 文档导航

| 文档 | 读它来解决什么 |
|------|---------------|
| [usage-guide.md](usage-guide.md) | 怎么装、怎么用、出错了怎么恢复、怎么改流水线 |
| [authoring-guide.md](authoring-guide.md) | 这类 skill 是怎么做出来的，想给第三个 BMAD 模块做一套时照着抄 |
| [gds-workflow-map.md](gds-workflow-map.md) | GDS 模块全部工作流速查，以及 GDS ↔ BMM 对应关系 |

## 三条最容易踩的坑

先说结论，细节在各文档里。

**1. 无人值守靠的是 subagent 隔离，不是什么 flag。**
每一步都跑在 Task subagent 里，subagent 没有向真人提问的通道，所以 GDS 的 `HALT` 菜单挡不住它——它会自己选一个继续。代价是那些判断被静默做掉了，所以流水线强制要求每步回报 `autonomous_decisions`。

**2. `yolo` 参数是失效的。**
仓库里已有的 `bmad-*` skill 在命令后面带 `yolo`，那是 BMAD v5 时代的写法。当前 BMAD-METHOD 源码里 `yolo` 出现 0 次，GDS 从来没有过。新 skill 一律不带。

**3. sprint-status.yaml 的键是混排的。**
`development_status` 里 `epic-1`、`epic-1-retrospective`、`1-2-slug` 三类键混在一起。用「以 epic 编号开头」这种朴素过滤会同时命中前两类，story 列表就脏了。分类顺序必须是：先 retrospective，再 epic，最后 story。

## 文件位置

```
skills/
├── gds-story-pipeline-worktree/
│   ├── SKILL.md
│   └── references/
│       ├── workflow-steps.md      # 5 步流水线 + 自主决策规则
│       └── sprint-status.md       # sprint-status.yaml 解析契约（两个 skill 共用）
└── gds-epic-pipeline-worktree/
    ├── SKILL.md
    └── references/
        └── epic-steps.md          # 前置/后置配置
```
