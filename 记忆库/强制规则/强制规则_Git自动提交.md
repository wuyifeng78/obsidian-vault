# 强制规则：Git 自动提交

> 所有改动可追溯、可回滚

## 提交时机

| 时机 | 说明 |
|------|------|
| 完成重要任务后 | 功能开发、文档撰写等 |
| 系统迭代后 | 规则更新、结构优化等 |
| 用户明确说 `commit` | 用户主动触发 |

## 提交规范

```bash
git add [具体文件]  # 不使用 git add -A
git commit -m "[类型]: [简短描述]"
```

### 提交类型

| 类型 | 说明 | 示例 |
|------|------|------|
| `content` | 内容相关 | `content: 添加大族激光分析笔记` |
| `system` | 系统优化 | `system: 更新强制规则` |
| `memory` | 记忆库更新 | `memory: 创建情景记忆 2026-03-08` |
| `task` | 任务管理 | `task: 完成任务归档` |
| `iteration` | 系统迭代 | `iteration: 优化存储路由规则` |

## 禁止操作

| 禁止 | 原因 |
|------|------|
| `git add -A` 全量添加 | 可能添加不相关文件 |
| force push | 破坏远程历史 |
| amend 不是自己的 commit | 篡改他人记录 |
| 未经用户确认就提交 | 用户应有控制权 |

## 自动提交脚本

创建 `/root/scripts/vault-commit.sh`：

```bash
#!/bin/bash
cd /root/obsidian-vault
if [[ -n $(git status --porcelain) ]]; then
  git add -A
  git commit -m "auto: $(date +%Y-%m-%d-%H%M) 自动提交"
fi
```

## 推送到远程（可选）

如果配置了 GitHub/Gitea：

```bash
# 添加远程仓库
git remote add origin git@github.com:username/obsidian-vault.git

# 推送（需要用户确认）
git push -u origin master
```

---

> **注意**：必须等用户说 `commit` 才能提交，不能自作主张
