# BMAD Pipeline Skill 制作指南

这份文档记录 `gds-story-pipeline-worktree` / `gds-epic-pipeline-worktree` 是怎么做出来的。
想给第三个 BMAD 模块（TEA、CIS、自建模块）做一套流水线时，照着这个流程走。

## 一、先搞清楚目标模块是什么

BMAD v6 是**模块化**的：core + BMM 是内置的，其余（GDS、TEA、CIS、BMB、bmad-loop）是独立仓库、独立安装、**独立命令前缀**。

模块清单是权威来源，直接读：

```bash
gh api "repos/bmad-code-org/BMAD-METHOD/contents/bmad-modules.yaml" --jq '.content' | base64 -d
```

关键字段：

| 字段 | 用途 |
|------|------|
| `code` | 命令前缀。GDS 是 `gds`，所有工作流都叫 `gds-xxx` |
| `url` | 模块源码仓库，命令表从这里挖 |
| `module-definition` | `module.yaml` 路径，产物目录配置在里面 |

**这一步不能靠猜。** 「GDS」这三个字母不查清单是推不出「BMad Game Dev Studio」的。

## 二、挖出模块的命令表

拉模块源码，读它的 `.claude-plugin/marketplace.json` —— `skills` 数组就是全部可用命令：

```bash
gh api "repos/<owner>/<repo>/contents/.claude-plugin/marketplace.json" --jq '.content' | base64 -d
```

再读 `docs/reference/workflows.md`（多数官方模块都有），按阶段分类，比逐个翻 SKILL.md 快得多。

产出一张对照表（本项目的结果见 [gds-workflow-map.md](gds-workflow-map.md)），把目标模块的工作流和你要复刻的那条流水线逐一对应。**对不上的地方最有信息量**——比如 GDS 没有 BMM 那种 `testarch-atdd`，得用 `test-design` + `test-automate` 两步拼；反过来 GDS 多出 `check-implementation-readiness` 和一整套 `gametest/*`，是 BMM 没有的。

## 三、读产物路径与状态机

从 `module.yaml` 读产物目录：

```yaml
planning_artifacts:
  default: "{output_folder}/planning-artifacts"      # GDD、architecture、UX
implementation_artifacts:
  default: "{output_folder}/implementation-artifacts" # sprint-status、story 文件
```

从 `sprint-status-template.yaml` 读状态机。**别假设各模块一样**——GDS 的 story 状态是 5 档（`backlog → ready-for-dev → in-progress → review → done`），比一些老文档写的多两档。

**最容易翻车的一点：** `development_status` 是**混排映射**，三类键挤在一起：

```yaml
development_status:
  epic-1: backlog                    # Epic 标记
  1-1-player-controller: done        # Story
  epic-1-retrospective: optional     # 复盘标记
```

朴素过滤会把 `epic-1-retrospective` 当成 story。分类顺序必须写死：**retrospective → epic → story**，且 story 模式必须要求首字符是数字。

这条规则值得单独开一个 reference 文件（本项目是 `references/sprint-status.md`），因为 story 和 epic 两个 skill 都要用——写两遍必然漂移。

## 四、确认自动化边界（最重要的一步）

**不要假设有 `yolo` 之类的开关。** 实际验证：

```bash
grep -rniE "\byolo\b" <模块源码>          # BMAD-METHOD 当前版本：0 命中
grep -rn "HALT\|<ask>" <模块源码>/src      # 找出所有硬停
grep -rn "headless\|non_interactive" <模块源码>/src
```

本项目的实测结果：

- **`yolo` 已经不存在**。仓库里已有的 `bmad-*` skill 还在命令后面带 `yolo`，那是 v5 遗留，当前版本完全无效。新 skill 不要抄。
- **`headless` 模式只覆盖设计阶段**（`gds-gdd` / `gds-prd` / `gds-ux` / `gds-create-game-brief` 各有一份 `references/headless.md`），生产阶段的 create-story / dev-story / code-review **都没有**。
- **`{{non_interactive}}` 全模块只出现 1 次**，在 `gds-retrospective`。
- **`gds-code-review` 有 4 处硬停**，且它与 BMM 的 `bmad-code-review` 是**逐字节相同的文件**（`diff` 结果 identical）。

### 真正的自动化机制

`Task subagent` 隔离。subagent 没有向真人提问的通道，HALT 菜单落到它头上时它只能自己选一个继续。

**这不是设计出来的，是副作用。** 现有的 `bmad-epic-pipeline-worktree` 之所以「能无人值守」，靠的也是这个，而不是它命令后面那个失效的 `yolo`。

副作用带来两个后果，做新 skill 时必须处理：

1. **决策质量不可控** → 用规则表约束（见下）
2. **决策不可见** → 强制回报（见下）

## 五、加自主决策约束

### 决策规则表

放在 `workflow-steps.md` 里，作为唯一真源：

| 场景 | 默认决策 |
|------|---------|
| CRITICAL / HIGH | 当场修复并重跑测试 |
| MEDIUM | 当场修复 |
| LOW | 写 backlog 文件，不修 |
| 缺文档 | 报 blocker，不编 |
| 无规则可依的「继续 vs 停止」 | 选保守项 |
| 其余二义性 | 返回 `blocked` |

原则：**能机械判定的给规则，需要业务判断的报 blocker。** 千万别让 subagent 猜游戏设计意图——缺一个机制、验收标准含糊、素材没有，都是 blocker，不是让它自己补。

### 强制回报契约

每个 Task prompt 尾部统一追加：

```
AUTONOMY CONTRACT
You are invoked by an automated pipeline. There is no human in this session.
Do not ask questions. When a workflow presents a numbered menu or a HALT gate,
apply the Autonomous Decision Rules and continue.

Your return value MUST end with this block:

  status: complete | partial | blocked
  reason: <one sentence, required when status is not complete>
  autonomous_decisions:
    - gate: <what the workflow asked>
      options: <what it offered>
      chose: <what you picked>
      because: <your reasoning>
```

父流水线累积所有 `autonomous_decisions`，在交付报告结尾统一打印。成本接近零，换来事后可审。

**这个设计借鉴自 [bmad-loop](https://github.com/bmad-code-org/bmad-loop)** —— BMAD 官方的无人值守编排器，它的两条核心原则值得抄：结构化 `result.json` 返回，以及「不信 LLM 自述、独立验证磁盘产物」。

## 六、Skill 骨架

### 分层

```
epic-pipeline-worktree        批量层：前置 → 循环调 story 层 → 后置
    └── story-pipeline-worktree   单元层：worktree → 流水线 → 状态 → 合并
            └── references/       配置层：步骤表、解析契约
```

**为什么分两层**：单 story 场景要能独立复用；把两者塞进一个文件会让分支逻辑膨胀（正是「晦涩性 + 僵化」两种坏味道）。

### 配置外置

流水线步骤、决策规则、状态解析全部放 `references/`，SKILL.md 只写编排逻辑。用户改流水线不需要动 SKILL.md。

### Phase 划分

| Phase | 谁执行 | 为什么 |
|-------|--------|--------|
| 建 worktree | 主 agent 自己 | 需要在会话里保住 `ORIGINAL_REPO_PATH` 等变量供后续用 |
| 流水线各步 | Task subagent | 上下文隔离——既省 token，也是自动化的来源 |
| 写状态 | 主 agent 自己 | 必须发生在合并前、worktree 内，才能进合并提交 |
| 合并 | 主 agent 自己 | 决策点，不能委派 |

### 三个易漏细节

1. **分支名加模块前缀**。`feature/gds-story-{KEY}` 而不是 `feature/story-{KEY}`——同一仓库同时跑两个模块的流水线时会直接撞名。
2. **状态写在合并之前**。写在合并后就丢了，因为 worktree 已被删。
3. **给每步声明「Expects」状态跃迁**。流水线用它检测某一步是否其实什么都没干——一个返回 success 但没推进状态的工作流，是最难查的失败模式。

## 七、检查清单

做新模块的流水线时逐条过：

- [ ] 从 `bmad-modules.yaml` 确认了模块 `code`（命令前缀）
- [ ] 从 `marketplace.json` 拉全了命令表
- [ ] 从 `module.yaml` 读了产物目录配置
- [ ] 从 `sprint-status-template.yaml` 读了完整状态机
- [ ] 实测 grep 确认了 `yolo` / `headless` / `non_interactive` 的真实支持情况
- [ ] grep 出了全部 `HALT` / `<ask>` 位置，分清「硬阻塞」和「守卫条件」
- [ ] 写了决策规则表，覆盖每个硬阻塞
- [ ] 加了 AUTONOMY CONTRACT 强制回报
- [ ] 分支名带模块前缀
- [ ] 状态写在合并前
- [ ] 每步有「Expects」跃迁
- [ ] sprint-status 解析规则抽成共用 reference

## 附：本仓库存量问题

做这套 skill 时顺带发现的，**尚未修复**，用现有 `bmad-*` skill 时注意：

| 问题 | 位置 | 影响 |
|------|------|------|
| `yolo` 参数失效 | `bmad-story-pipeline*/references/workflow-steps.md` 全部步骤 | 无实际作用，纯噪音。BMAD 当前版本 0 命中 |
| 指向已废弃命令 | 同上，`/bmad-create-story`、`/bmad-dev-story` | 二者在当前 BMM 里位于 `v6-shims/`，frontmatter 写明 `Deprecated: bmad-build is now the official implementation method`。官方实现已换成 `bmad-build` / `bmad-build-auto` |

修的话就是把 `yolo` 去掉、命令换成 `/bmad-build`，但需要在真实 BMM 项目上跑一次验证——本次未做，故未改。
