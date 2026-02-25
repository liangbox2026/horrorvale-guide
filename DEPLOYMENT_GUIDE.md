# 🎮 HorrorVale 游戏站 - 部署上线指南

_从本地文件到正式上线_

**状态**: 🟡 准备部署  
**更新时间**: 2026-02-25 11:32 UTC

---

## 📊 项目现状

### ✅ 已完成

| 任务 | 状态 | 说明 |
|------|------|------|
| 关键词验证 | ✅ | 4.5/5.0 分 (YouTube 2.16K 订阅，itch.io 4.9 星) |
| 网站创建 | ✅ | index.html 已更新为评论站模式 |
| SEO 内容 | ✅ | 包含游戏特色/FAQ/购买链接 |
| 配置文件 | ✅ | config.json 包含联盟链接 |

### ⏳ 待完成

| 任务 | 优先级 | 预计时间 |
|------|--------|----------|
| 部署到 GitHub Pages | 🔴 高 | 10 分钟 |
| 提交 Google Search Console | 🔴 高 | 5 分钟 |
| 开始外链建设 | 🟡 中 | 持续 |
| 设置 Google Analytics | 🟡 中 | 10 分钟 |

---

## 🚀 部署方案 (3 选 1)

### 方案 A: GitHub Pages (推荐 ⭐)

**优势**: 免费、快速、自带 HTTPS、易管理

**步骤**:

```bash
# 1. 初始化 git 仓库
cd /root/.openclaw/workspace/game_sites/horrorvale
git init
git add .
git commit -m "HorrorVale game review site - Initial commit"

# 2. 创建 GitHub 仓库
# 访问 https://github.com/new
# 仓库名：horrorvale-guide
# 公开仓库

# 3. 推送代码
git remote add origin https://github.com/YOUR_USERNAME/horrorvale-guide.git
git branch -M main
git push -u origin main

# 4. 启用 GitHub Pages
# Settings → Pages → Source: main branch → Save
# 访问：https://YOUR_USERNAME.github.io/horrorvale-guide/
```

**预计上线时间**: 15 分钟

---

### 方案 B: Vercel

**优势**: 自动 HTTPS、全球 CDN、自定义域名免费

**步骤**:

```bash
# 1. 安装 Vercel CLI
npm install -g vercel

# 2. 部署
cd /root/.openclaw/workspace/game_sites/horrorvale
vercel --prod

# 3. 按提示操作
# - 登录 Vercel 账号
# - 确认部署配置
# - 获得域名：https://horrorvale-guide.vercel.app
```

**预计上线时间**: 10 分钟

---

### 方案 C: Netlify

**优势**: 拖拽部署、表单功能、自动 HTTPS

**步骤**:

```bash
# 1. 安装 Netlify CLI
npm install -g netlify-cli

# 2. 部署
cd /root/.openclaw/workspace/game_sites/horrorvale
netlify deploy --prod

# 3. 获得域名：https://horrorvale-guide.netlify.app
```

**预计上线时间**: 10 分钟

---

## 📁 项目文件清单

```
game_sites/horrorvale/
├── index.html          ✅ 完整网站 (已更新为评论站)
├── content.md          ✅ SEO 内容
├── config.json         ✅ 配置文件 (含联盟链接)
├── DEPLOYMENT.md       ✅ 部署指南
├── PROJECT.md          ✅ 项目总览
├── VALIDATION_REPORT.md ✅ 验证报告 (4.5/5.0 分)
└── README.md           ⏳ 待创建 (部署说明)
```

---

## 🔍 SEO 优化检查清单

### On-Page SEO

- [x] Title 标签包含关键词 "HorrorVale"
- [x] Meta description 描述游戏特色
- [x] H1/H2 标题结构清晰
- [x] 包含购买链接 (Steam, itch.io)
- [x] FAQ 结构化内容
- [x] 游戏特色表格
- [ ] 添加 Schema.org 结构化数据 (待优化)

### 关键词布局

| 关键词 | 出现次数 | 位置 |
|--------|----------|------|
| HorrorVale | 15+ | 标题/H1/H2/正文 |
| Horror RPG | 5+ | H2/正文 |
| BatWorks | 3+ | 正文/表格 |
| Steam | 5+ | 购买链接/正文 |
| 50+ hours | 3+ | 特色/表格 |

---

## 🔗 外链建设计划

### 第 1 周 (2026-02-25 ~ 03-03)

| 平台 | 动作 | 目标外链数 |
|------|------|------------|
| Reddit r/horror | 发帖分享指南 | 1-2 条 |
| Reddit r/RPG | 评论提及 | 2-3 条 |
| Discord HorrorVale | 分享指南 | 1 条 |
| Twitter | 发推@BatWorks | 3-5 条 |

### 第 2-4 周

| 平台 | 动作 | 目标外链数 |
|------|------|------------|
| Steam 社区 | 指南帖子 | 1 条 |
| itch.io 评论 | 游戏评论带链接 | 1 条 |
| 游戏博客 | 客座文章 | 1-2 条 |
| Pinterest | 创建 Pin 图 | 5 条 |

**月目标**: 10-20 条高质量外链

---

## 📊 成功指标

| 时间 | 目标 | 衡量方式 |
|------|------|----------|
| **第 1 周** | 网站上线 | 可访问 URL |
| **第 2 周** | Google 收录 | Search Console |
| **第 1 月** | 50 访问/天 | Google Analytics |
| **第 2 月** | 关键词前 20 | 手动搜索 |
| **第 3 月** | 联盟点击 10+ | Steam/itch.io 后台 |

---

## 💰 变现模式

### 联盟营销

| 平台 | 佣金 | 预计转化 |
|------|------|----------|
| Steam | 无官方联盟 | 引流到 Steam |
| itch.io | 无官方联盟 | 直接支持 |
| Amazon Associates | 4-8% | 游戏周边 |

**策略**: 先积累流量，后申请官方联盟计划

---

## ⚠️ 注意事项

### 法律合规

- [x] 明确标注是粉丝评论站 (非官方)
- [x] 使用游戏官方图片 (合理使用)
- [x] 包含购买链接 (非盗版)
- [ ] 添加免责声明 (待添加)

### 版权风险

- ✅ 使用 itch.io 官方图片 (允许)
- ✅ 链接到官方购买页面 (支持)
- ❌ 不提供游戏下载 (避免侵权)
- ❌ 不声称是官方网站 (避免误导)

---

## 📝 下一步行动

### 立即执行 (今天)

```bash
# 1. 选择部署平台 (推荐 GitHub Pages)
cd /root/.openclaw/workspace/game_sites/horrorvale

# 2. 初始化 git
git init && git add . && git commit -m "HorrorVale guide site"

# 3. 创建 GitHub 仓库并推送
# 访问 https://github.com/new → 创建 horrorvale-guide
git remote add origin https://github.com/YOUR_USERNAME/horrorvale-guide.git
git push -u origin main

# 4. 启用 Pages
# Settings → Pages → Source: main branch
```

### 本周完成

- [ ] 部署上线
- [ ] 提交 Google Search Console
- [ ] 添加 Google Analytics
- [ ] Reddit 发帖分享

### 本月完成

- [ ] 建设 10+ 外链
- [ ] 优化 SEO 内容
- [ ] 监控流量数据
- [ ] 申请联盟计划

---

## 🔗 相关资源

- [GitHub Pages 文档](https://pages.github.com/)
- [Google Search Console](https://search.google.com/search-console)
- [Steam 联盟计划](https://partner.steamgames.com/doc/marketing/affiliates)
- [HorrorVale 官方](https://batworks.itch.io/horrorvale)

---

_创建时间：2026-02-25_
_状态：准备部署_
_下一步：选择部署平台 → 推送代码 → 上线_
