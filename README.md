# shuiye-task

<!-- skillgit:start -->
> 这是 Codex skill **shuiye-task** 的远程仓库，由 `shuiye-skillgit` 管理展示内容。

## 用途

将当前项目的 PRD 转换为可执行、可追踪的开发任务，并根据 PRD、UI 原型和完成状态增量维护任务文档。当用户需要生成 doc/task.md、同步需求变更、补充页面任务、查看进度或更新功能版本时使用。

## 调用方式

```text
$shuiye-task
$shuiye-task update
$shuiye-task updateui
$shuiye-task status
$shuiye-task status-update <状态> <任务ID...>
$shuiye-task help
$shuiye-task upgrade <优化想法>
```

## Skill 结构

```text
shuiye-task/
├── SKILL.md
├── agents/ (1 file)
├── references/ (1 file)
└── assets/ (1 file)
```

## 安装

远程仓库包含展示用 `README.md`，安装到 Codex 时不复制该文件：

```bash
tmp_dir="$(mktemp -d)"
git clone git@github.com:shuiye-skills/shuiye-task.git "$tmp_dir/shuiye-task"
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/shuiye-task"
rsync -a --exclude='.git/' --exclude='README.md' \
  "$tmp_dir/shuiye-task/" \
  "${CODEX_HOME:-$HOME/.codex}/skills/shuiye-task/"
rm -rf "$tmp_dir"
```

安装后入口位于：

```text
${CODEX_HOME:-$HOME/.codex}/skills/shuiye-task/SKILL.md
```
<!-- skillgit:end -->
