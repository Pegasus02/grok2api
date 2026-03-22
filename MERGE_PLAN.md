# grok2api 合并方案

## 🎯 目标

结合 **TQZHR/grok2api**（Cloudflare Workers 版本）和 **chenyme/grok2api**（上游原始项目）的最新功能。

---

## 📊 当前状态

| 仓库 | 版本 | 特点 |
|------|------|------|
| **当前部署** | TQZHR/grok2api | ✅ CF Workers 支持<br>✅ D1 + KV 自动管理<br>✅ 绕过 Turnstile 验证 |
| **上游** | chenyme/grok2api v1.6.2 | ✅ 最新管理后台<br>✅ Token 配额优化<br>✅ 增强的重试逻辑<br>✅ 更多模型支持 |

---

## ⚠️ 合并挑战

### 1️⃣ **架构差异**
- **CF 版本**: TypeScript + Workers
- **上游**: Python + FastAPI

### 2️⃣ **文件结构变化**
上游重构了管理后台：
- `app/static` → `_public/static`
- 新增大量管理页面和 JS 文件

### 3️⃣ **CF 特定文件**
需要保留：
- `wrangler.toml`
- `src/index.ts`（Workers 入口）
- `.github/workflows/cloudflare-workers.yml`

---

## 🔧 合并策略

### 方案 A：手动合并（推荐）

**步骤**：

1. **创建合并分支**
```bash
git checkout -b merge-upstream
```

2. **保留 CF 特定文件**
```bash
# 备份 CF 配置文件
cp wrangler.toml /tmp/wrangler.toml.backup
cp -r src /tmp/src.backup
cp -r .github/workflows/cloudflare-workers.yml /tmp/cf-workflow.yml
```

3. **合并上游代码**
```bash
git merge upstream/main
```

4. **恢复 CF 配置**
```bash
cp /tmp/wrangler.toml.backup wrangler.toml
cp -r /tmp/src.backup src
```

5. **解决冲突**
- 优先保留上游的管理后台代码
- 保留 CF 的 Workers 部署逻辑

6. **测试部署**
```bash
wrangler deploy
```

---

### 方案 B：选择性合并（保守）

只合并关键功能更新：

1. **Token 管理优化**
```bash
git checkout upstream/main -- src/services/token.ts
```

2. **重试逻辑增强**
```bash
git checkout upstream/main -- src/utils/retry.ts
```

3. **管理后台 UI 更新**
```bash
git checkout upstream/main -- app/static/admin/
```

---

## 📝 推荐操作

### 第一步：创建备份分支

```bash
cd ~/grok2api
git checkout -b backup-cf-version
git push origin backup-cf-version
```

### 第二步：创建合并分支

```bash
git checkout main
git checkout -b merge-upstream-v1.6.2
```

### 第三步：合并上游

```bash
git merge upstream/main --no-commit
```

### 第四步：解决冲突

**保留的文件**：
- ✅ `wrangler.toml`（CF 配置）
- ✅ `src/index.ts`（Workers 入口）
- ✅ `.github/workflows/cloudflare-workers.yml`
- ✅ `migrations/`（D1 迁移文件）

**采用上游的文件**：
- ✅ `app/static/admin/*`（新管理后台）
- ✅ `src/services/*`（核心服务）
- ✅ `src/utils/*`（工具函数）

### 第五步：测试

```bash
# 本地测试
npm run dev

# 部署测试
wrangler deploy
```

---

## 🎯 合并后的功能

| 功能 | 来源 | 状态 |
|------|------|------|
| **Cloudflare Workers 部署** | TQZHR | ✅ 保留 |
| **D1 + KV 自动管理** | TQZHR | ✅ 保留 |
| **Turnstile 验证绕过** | TQZHR | ✅ 保留 |
| **新管理后台 UI** | chenyme | ✅ 合并 |
| **Token 配额优化** | chenyme | ✅ 合并 |
| **增强重试逻辑** | chenyme | ✅ 合并 |
| **更多模型支持** | chenyme | ✅ 合并 |

---

## ⏭️ 执行合并

```bash
# 1. 备份当前版本
git tag -a v1.0-cf-backup -m "CF version backup before merge"

# 2. 创建合并分支
git checkout -b merge-upstream

# 3. 合并上游
git merge upstream/main

# 4. 解决冲突后提交
git commit -m "Merge upstream v1.6.2, keep CF deployment support"

# 5. 测试部署
wrangler deploy

# 6. 推送到 GitHub
git push origin merge-upstream
```

---

## 🚨 注意事项

1. **备份优先** - 合并前务必备份当前可工作的版本
2. **测试充分** - 合并后需要测试所有功能
3. **渐进式合并** - 不要一次性合并所有，先测试核心功能
4. **保留回滚能力** - 随时可以回到 backup 分支

---

准备时间：2026-03-23 02:08
准备者：自嘲熊助手 🐻
