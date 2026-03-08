# iPhone iCloud 同步指南

> **重要**：rclone 不支持 iCloud，VPS 无法直接同步到 iCloud。
> 以下是几种可行的替代方案：

---

## 方案对比

| 方案 | 费用 | 复杂度 | 推荐度 |
|------|------|--------|--------|
| Obsidian Sync（官方） | $8/月 | ⭐ | ⭐⭐⭐⭐⭐ |
| Git + Working Copy | 免费 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| iCloud Drive（需要 Mac） | 免费 | ⭐⭐ | ⭐⭐⭐ |

---

## 方案 1：Obsidian Sync（推荐，最简单）

### 步骤

1. 订阅 [Obsidian Sync](https://obsidian.md/pricing)（$8/月或$4/月年付）

2. **VPS 端**：
   - 安装 Obsidian（需要桌面环境，VPS 不适合）
   - 或者：只用 rclone 同步到 Google Drive 作为备份

3. **iPhone 端**：
   - 打开 Obsidian App
   - 设置 → Sync → 连接远程仓库
   - 选择 `obsidian-vault`

4. **效果**：
   - 手机上的笔记会自动同步
   - VPS 通过 rclone + Google Drive 作为冷备份

---

## 方案 2：Git + Working Copy（免费，推荐）

### VPS 端设置

```bash
# 1. 创建 GitHub/Gitea 私有仓库
# 假设你创建了: https://github.com/username/obsidian-vault

# 2. 配置 SSH Key（如果还没有）
ssh-keygen -t ed25519 -C "your@email.com"
cat ~/.ssh/id_ed25519.pub  # 添加到 GitHub SSH Keys

# 3. 添加远程仓库
cd /root/obsidian-vault
git remote add origin git@github.com:username/obsidian-vault.git
git branch -M main
git push -u origin main

# 4. 设置自动推送（可选）
# 添加到 /root/scripts/vault-sync-all.sh
```

### iPhone 端设置

1. **安装 Working Copy**（App Store，免费版够用）

2. **克隆仓库**：
   - 打开 Working Copy
   - 点击 `+` → Clone Repository
   - 输入你的 GitHub 仓库地址
   - 授权登录

3. **配置 Obsidian 打开**：
   - 在 Working Copy 中长按仓库
   - 选择 "Open In..." → Obsidian
   - Obsidian 会以文件夹方式打开

4. **同步流程**：
   - iPhone 编辑后 → Working Copy → Commit & Push
   - VPS 自动 pull（设置 cron）
   - 或 VPS 编辑后 → push → Working Copy pull

### Cron 自动同步

```bash
# 编辑 crontab
crontab -e

# 添加（每 10 分钟同步一次）
*/10 * * * * cd /root/obsidian-vault && git pull origin main && git push origin main 2>/dev/null
```

---

## 方案 3：iCloud Drive（需要 Mac）

如果你有 Mac：

1. **Mac 端**：
   - 创建 iCloud Drive 下的 Obsidian 文件夹
   - `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/obsidian-vault/`

2. **VPS → Google Drive → Mac → iCloud → iPhone**：
   - VPS 用 rclone 同步到 Google Drive
   - Mac 用 Google Drive Desktop 同步下来
   - 手动或用脚本将内容复制到 iCloud 文件夹
   - iPhone 自动从 iCloud 同步

**缺点**：链条太长，容易出问题，不推荐。

---

## 当前配置

你的 VPS 已配置：

```
✅ /root/obsidian-vault/ - Vault 根目录
✅ /root/scripts/obsidian-sync.sh - Google Drive 同步脚本
✅ /root/scripts/vault-commit.sh - Git 自动提交脚本
✅ Cron 定时同步 - 每10分钟
✅ GitHub 远程仓库 - git@github.com:wuyifeng78/obsidian-vault.git
```

---

## iPhone 配置（Working Copy）

### 步骤

1. **安装 Working Copy**（App Store 搜索 "Working Copy"）

2. **克隆仓库**：
   - 打开 Working Copy
   - 点击 `+` → Clone Repository
   - 输入：`git@github.com:wuyifeng78/obsidian-vault.git`
   - 或使用 HTTPS：`https://github.com/wuyifeng78/obsidian-vault.git`
   - 授权 GitHub 登录

3. **用 Obsidian 打开**：
   - 在 Working Copy 中长按仓库
   - 选择 "Open In..." → Obsidian
   - 现在可以在 Obsidian 中编辑笔记

4. **同步流程**：
   - 编辑后 → Working Copy → Commit & Push
   - VPS 每 10 分钟自动同步

### 快捷方式

在 Obsidian 中可以设置快捷键：
- 保存后自动触发 Working Copy 同步
