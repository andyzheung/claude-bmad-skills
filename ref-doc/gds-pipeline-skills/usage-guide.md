# GDS Pipeline Skills 使用指南

## 前置条件

1. **项目已安装 GDS 模块**。检查 `_bmad/gds/` 目录存在，或运行 `/gds-sprint-status` 不报「模块未安装」。
   未安装时：

   ```bash
   npx bmad-method install     # 在模块选择里勾选 BMad Game Dev Studio
   ```

2. **已生成 sprint-status.yaml**。由 `/gds-sprint-planning` 从 epics 文件生成。没有它两个 skill 都会直接停下。

3. **git 工作区干净**。skill 会创建 worktree，未提交的改动会造成混乱。

4. **规划产物齐备**：`gdd.md`、`epics.md`、`architecture.md`（默认在 `_bmad-output/planning-artifacts/`）。

## 安装 skill

仓库根目录已注册这两个 skill，按 [仓库 README](../../README.md) 的任一种方式安装即可。手动方式：

```bash
cp -r skills/gds-story-pipeline-worktree ~/.claude/skills/
cp -r skills/gds-epic-pipeline-worktree ~/.claude/skills/
```

## 命令

### 交付整个 Epic

```bash
/gds-epic-pipeline-worktree 3      # 指定 Epic 3
/gds-epic-pipeline-worktree        # 自动选：最小的、含未完成 story 的 Epic
```

### 交付单个 story

```bash
/gds-story-pipeline-worktree 1-2-camera-follow    # 完整 key
/gds-story-pipeline-worktree 1-2                  # 前缀，唯一匹配时自动展开
/gds-story-pipeline-worktree                      # 自动选第一个未完成的
```

前缀匹配到 0 个或多个时会停下来列出候选，不会猜。

## Epic 流水线的完整流程

```
Phase 0   确定 EPIC_NUM
Phase 1   /gds-check-implementation-readiness   ← 可关闭
          └─ 不通过且 on_fail=stop → 报告缺口并退出，不碰任何 story
Phase 2   收集未完成 story 列表，epic-N → in-progress
Phase 3   逐个 /gds-story-pipeline-worktree（串行，失败即停）
Phase 4   全部 done → epic-N: done
Phase 5   /gds-retrospective → epic-N-retrospective: done   ← 可关闭
```

每个 story 内部：

```
Phase 1   建 worktree（分支 feature/gds-story-{KEY}）
Phase 2   5 步流水线
          1. /gds-create-story    backlog → ready-for-dev
          2. /gds-test-design
          3. /gds-dev-story       ready-for-dev → in-progress → review
          4. /gds-code-review
          5. /gds-test-review
Phase 3   写状态 done（在 worktree 内，先于合并）
Phase 4   满足条件则合并并清理 worktree，否则保留
```

## 关于「无需人工介入」

**能做到不中断，但代价要知道。**

GDS 的 `gds-code-review` 里有 4 处硬停：

> **HALT** — I am waiting for your numbered choice. Reply with only the number.

流水线之所以不卡，是因为每步跑在 Task subagent 里，subagent 没有向真人提问的通道，只能自己选一个继续。**这不是配置出来的自动化，是上下文隔离的副作用。**

所以流水线做了两层约束：

**一、预设决策规则**（在 `workflow-steps.md` 里，可改）：

| 场景 | 默认决策 |
|------|---------|
| CRITICAL / HIGH 发现 | 当场修复并重跑测试 |
| MEDIUM 发现 | 当场修复 |
| LOW 发现 | 写入 `{story}-backlog.md`，不修 |
| 缺必需文档 | 报为 blocker，不编内容 |
| 「继续 vs 停止」且无规则适用 | 选更保守的那个 |
| 规则覆盖不到的二义性 | 返回 `blocked` + 一句话原因 |

**二、强制回报**。每步必须返回 `autonomous_decisions` 块，逐条列出替你做的决定、当时选项、选了什么、依据是什么。交付报告结尾统一打印：

```
🤖 Autonomous Decisions Across Epic 3 (4)

   [3-2-boss-arena / Step 4] gds-code-review
   Gate: 2 MEDIUM findings — fix now / defer / ignore?
   Chose: fix now
   Because: decision rules say MEDIUM is fixed in place
   ...
```

**这一段必须看。** 每一行都是本该由你拍板的判断。

**唯一建议人工把关的地方**是 `gds-check-implementation-readiness`——它的最终 readiness 结论是自主决策里最难预判的一个。想要人把关就在 `epic-steps.md` 里设 `enabled: false`，开工前自己手动跑一次。

## 出错恢复

失败时流水线会停下并保留 worktree。

```bash
git worktree list                                # 找到它
cd ../{项目名}-gds-story-{STORY_KEY}              # 进去
# 手工修复
git add . && git commit -m "fix: resolve issues"
cd -                                             # 回主仓库
git merge feature/gds-story-{STORY_KEY}
git worktree remove ../{项目名}-gds-story-{STORY_KEY}

/gds-epic-pipeline-worktree 3                    # 重跑，已 done 的自动跳过
```

如果是**跑偏**而不只是失败（实现和设计对不上），先跑 `/gds-correct-course` 分析偏差再重试。

## 自定义流水线

### 加一步

编辑 `skills/gds-story-pipeline-worktree/references/workflow-steps.md`：

```markdown
### Step 3: Test Automate

- Command: `/gds-test-automate {STORY_ID}`
- Description: Generate executable tests from the designed scenarios
- Expects: no status change
- Return: test files created, initial run result
```

记得给出「Expects」——流水线用它检测某一步是否其实什么都没干。

### 常见改动

| 想要 | 怎么改 |
|------|--------|
| 真正可执行的 ATDD 红灯 | 在 test-design 后插 `/gds-test-automate` |
| 每个 story 卡帧率 | 在 test-review 前插 `/gds-performance-test`（需要引擎能出包，很贵） |
| 跳过代码评审 | 删掉 Step 4，同步放宽 Merge Conditions |
| 改自主决策倾向 | 编辑 workflow-steps.md 的决策规则表 |
| 关掉 readiness 前置 | `epic-steps.md` 里 `enabled: false` |
| readiness 只警告不拦截 | `epic-steps.md` 里 `on_fail: warn` |

## 已知限制

- **只能串行**。同一 Epic 内的 story 常共用场景、预制体、输入映射，并行 worktree 会在二进制引擎资源上产生 git 无法合并的冲突。
- **不做跨 Epic 编排**。一次一个 Epic。
- **不验证引擎能出包**。流水线信任 `/gds-dev-story` 的测试结果；想真正验证请把 `/gds-performance-test` 或 `/gds-e2e-scaffold` 加进流水线。
- **分支名带 `gds-` 前缀**（`feature/gds-story-{KEY}`），与 BMM 流水线的 `feature/story-{KEY}` 区分。同一仓库同时用两个模块时这是必需的。
