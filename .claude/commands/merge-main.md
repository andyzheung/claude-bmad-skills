---
allowed-tools: Bash, Grep, Read, Edit, TodoWrite
description: 将远程dev分支安全合并到远程main分支
---

# 🔀 安全合并main分支命令

你将执行一个**安全的分支合并流程**，将远程dev分支合并到远程main分支。

## 🛡️ 安全合并策略：

### 📊 1. 合并前安全检查
- **验证dev分支状态**：确认dev分支已经推送到远程
- **检查main分支权限**：确认有main分支的推送权限
- **查看分支差异**：分析dev和main之间的差异
- **冲突预检查**：提前识别可能的合并冲突

### 🔍 2. 分支状态分析
- **远程分支同步检查**：确认本地分支与远程分支同步
- **提交历史分析**：查看dev分支上的新提交
- **文件变更统计**：统计将要合并的文件变更数量

## 📋 执行操作序列：

### 🔍 1. 预检查阶段
- **检查当前分支状态**：运行 `git status` 确认工作区干净
- **获取远程最新信息**：`git fetch origin` 更新远程分支信息
- **验证分支存在**：确认远程origin/dev和origin/main分支存在
- **检查本地分支同步**：确认本地main分支是否需要更新

### 📊 2. 合并分析阶段
- **查看分支差异**：`git log origin/main..origin/dev --oneline` 查看待合并提交
- **统计文件变更**：`git diff --stat origin/main origin/dev` 分析变更统计
- **识别潜在冲突**：检查是否有文件在两个分支上都被修改

### 🔀 3. 执行合并阶段
- **切换到main分支**：`git checkout main`
- **更新本地main**：`git pull origin main` 确保本地main最新
- **执行合并**：`git merge origin/dev --no-ff -m "merge: 合并dev分支到main"`
  - 使用 `--no-ff` 确保创建合并提交
  - 保留完整的分支历史记录
- **推送到远程**：`git push origin main`

### 🔄 4. 后续同步阶段
- **切换回dev分支**：`git checkout dev`
- **重置dev到main**：`git reset --hard main` 确保dev分支与main完全同步
- **强制推送dev分支**：`git push origin dev --force-with-lease`
- **验证同步状态**：确保dev分支与main分支完全一致

## ⚠️ 冲突处理策略：

### 🚨 自动冲突检测
如果检测到合并冲突：
1. **停止合并过程**：不强制执行有冲突的合并
2. **详细冲突报告**：列出冲突文件和冲突原因
3. **解决方案指导**：提供具体的冲突解决步骤
4. **回滚选项**：提供安全回滚到合并前状态的方法

### 🔧 冲突解决指导
```bash
# 手动解决冲突的标准流程
git checkout main
git pull origin main
git merge origin/dev
# 如果有冲突，编辑冲突文件
git add .
git commit -m "resolve: 解决dev合并到main的冲突"
git push origin main
```

## 📈 合并成功验证：

合并完成后确保：
- ✅ main分支包含dev分支的所有新提交
- ✅ 远程main分支已更新
- ✅ 本地工作目录切换回dev分支
- ✅ 没有未解决的git冲突
- ✅ 分支历史保持清晰（有明确的合并节点）

## 📊 合并信息报告：

执行完成后提供：
- 📝 合并的提交数量和主要变更
- 📁 影响的文件数量和类型
- 🔄 分支状态和同步情况
- ⏰ 合并时间戳和操作记录

## 🚀 开始执行：

**立即开始安全合并流程：**
1. 检查远程分支状态
2. 分析合并影响
3. 执行安全合并
4. 验证合并结果

**执行原则：安全第一，确保数据完整性**