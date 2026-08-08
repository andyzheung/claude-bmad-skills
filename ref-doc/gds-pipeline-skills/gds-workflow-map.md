# GDS 工作流全景与 BMM 对照

数据来源：`bmad-code-org/bmad-module-game-dev-studio` v0.6.0 的
`.claude-plugin/marketplace.json` 与 `docs/reference/workflows.md`。

## 模块基本信息

| 项 | 值 |
|----|----|
| 名称 | BMad Game Dev Studio（BMGD） |
| 命令前缀 `code` | `gds` |
| 仓库 | `bmad-code-org/bmad-module-game-dev-studio` |
| npm 包 | `bmad-game-dev-studio` |
| 与 BMM 关系 | **平行的独立模块**，不是 BMM 的插件 |
| 支持引擎 | Unity / Unreal / Godot / Phaser / Roblox / 自定义 |

产物目录（`src/module.yaml`）：

| 变量 | 默认值 | 放什么 |
|------|--------|--------|
| `planning_artifacts` | `{output_folder}/planning-artifacts` | game-brief、gdd、narrative、architecture、ux |
| `implementation_artifacts` | `{output_folder}/implementation-artifacts` | sprint-status、story 文件、review、retrospective |
| `project_knowledge` | `docs` | 文档、调研、参考资料 |

## Agent 名册

| Agent | 角色 | 负责的工作流 |
|-------|------|-------------|
| Samus Shepard 🎲 | Game Designer | brainstorm-game、game-brief、gdd、narrative |
| Cloud Dragonborn 🏛️ | Game Architect | game-architecture、generate-project-context、correct-course |
| Link Freeman 🕹️ | Game Developer | dev-story、code-review |
| Max | Game Scrum Master | sprint-planning、sprint-status、create-story、retrospective |
| GLaDOS | Game QA | 全部 `gametest/*` |
| Indie 🎮 | Game Solo Dev | quick-dev |
| Paige 📚 | Technical Writer | document-project |

## 全部工作流（按阶段）

### 1 · 预生产

| 命令 | 产出 |
|------|------|
| `/gds-brainstorm-game` | 游戏概念 |
| `/gds-create-game-brief` | `game-brief.md` |
| `/gds-domain-research` | 领域调研报告 |

### 2 · 设计

| 命令 | 产出 |
|------|------|
| `/gds-gdd` | `gdd.md`，内置 24 种游戏类型模板 |
| `/gds-prd` | `prd.md` |
| `/gds-create-narrative` | `narrative.md` |
| `/gds-ux` / `/gds-create-ux-design` | `DESIGN.md` + `EXPERIENCE.md` |

24 种游戏类型模板：动作平台、冒险、卡牌、格斗、恐怖、放置增量、银河恶魔城、MOBA、聚会、解谜、竞速、音游、Roguelike、RPG、沙盒、射击、模拟、体育、生存、策略、文字、塔防、回合战术、视觉小说。

### 3 · 技术

| 命令 | 产出 |
|------|------|
| `/gds-game-architecture` | `architecture.md`，含引擎专属模式 |
| `/gds-generate-project-context` | `project-context.md` |
| `/gds-create-epics-and-stories` | `epics.md` |
| `/gds-check-implementation-readiness` | readiness 报告 |

### 4 · 生产

| 命令 | 产出 | 流水线里的位置 |
|------|------|--------------|
| `/gds-sprint-planning` | `sprint-status.yaml` | 前置（手动跑一次） |
| `/gds-sprint-status` | 进度报告 | 不在流水线内 |
| `/gds-create-story` | story 文件 | Story Step 1 |
| `/gds-dev-story` | 实现代码 | Story Step 3 |
| `/gds-code-review` | 评审报告 | Story Step 4 |
| `/gds-retrospective` | 复盘记录 | Epic 后置 |
| `/gds-correct-course` | 偏差分析 | 失败恢复 |
| `/gds-investigate` | case file | 不在流水线内 |

### gametest · 测试

| 命令 | 产出 | 流水线里的位置 |
|------|------|--------------|
| `/gds-test-framework` | 测试框架初始化 | 项目级，跑一次 |
| `/gds-test-design` | 测试场景 | Story Step 2 |
| `/gds-test-automate` | 自动化测试 | 可选插入 |
| `/gds-test-review` | 覆盖度报告 | Story Step 5 |
| `/gds-e2e-scaffold` | E2E 脚手架 | 项目级 |
| `/gds-playtest-plan` | 试玩计划 | 需真人，不适合流水线 |
| `/gds-performance-test` | 性能基准 | 可选插入（需引擎能出包） |

### 其他

| 命令 | 产出 |
|------|------|
| `/gds-document-project` | 现有项目文档化 |
| `/gds-quick-dev` | 快速迭代（Quick Flow） |

## GDS ↔ BMM 对照

| 流水线环节 | BMM | GDS | 备注 |
|-----------|-----|-----|------|
| 创建 story | `/bmad-create-story` ⚠️ | `/gds-create-story` | BMM 侧已废弃，官方改用 `/bmad-build` |
| 测试红灯 | `/bmad-testarch-atdd`（TEA 模块） | `/gds-test-design` + `/gds-test-automate` | GDS 无单一对应物，需两步拼 |
| 开发 | `/bmad-dev-story` ⚠️ | `/gds-dev-story` | BMM 侧已废弃 |
| 代码评审 | `/bmad-code-review` | `/gds-code-review` | **两文件逐字节相同** |
| 覆盖度 | `/bmad-testarch-trace`（TEA 模块） | `/gds-test-review` | |
| Epic 前置 | — | `/gds-check-implementation-readiness` | GDS 独有 |
| Epic 后置 | `/bmad-retrospective` | `/gds-retrospective` | |
| 纠偏 | `/bmad-correct-course` | `/gds-correct-course` | |
| 游戏专属 | — | 全部 `gametest/*` | GDS 独有 |

⚠️ = 该命令在当前 BMM 里位于 `v6-shims/`，frontmatter 标注为 deprecated。

## sprint-status.yaml 结构

```yaml
generated: 05-06-2-2025 21:30
project: My Awesome Game
project_key: NOKEY
tracking_system: file-system
story_location: "..."

development_status:
  epic-1: backlog                    # Epic 标记
  1-1-player-controller: done        # Story
  1-2-camera-follow: ready-for-dev   # Story
  epic-1-retrospective: optional     # 复盘标记

  epic-2: backlog
  2-1-enemy-ai: backlog
  epic-2-retrospective: optional
```

### 键分类（顺序不能反）

| 顺序 | 类型 | 正则 |
|------|------|------|
| 1 | 复盘标记 | `^epic-(\d+)-retrospective$` |
| 2 | Epic 标记 | `^epic-(\d+)$` |
| 3 | Story | `^(\d+)-(\d+)-.+$` |

先判复盘、再判 epic、最后判 story。story 模式必须要求首字符是数字，否则 `epic-1` 也会被误认。

### 状态机

```
Story:  backlog → ready-for-dev → in-progress → review → done
Epic:   backlog → in-progress → done
Retro:  optional → done
```

流水线视角：story 状态只要不是 `done` 就算「未完成」。

## 参考链接

- [GDS 模块仓库](https://github.com/bmad-code-org/bmad-module-game-dev-studio)
- [BMAD-METHOD 主仓库](https://github.com/bmad-code-org/BMAD-METHOD)
- [bmad-loop（官方无人值守编排器，目前仅支持 BMM）](https://github.com/bmad-code-org/bmad-loop)
