# 🎮 HorrorVale 游戏站部署指南

_从 0 到上线的完整流程_

---

## 📁 项目文件

```
game_sites/horrorvale/
├── index.html      # 完整网站 (3.4KB)
├── content.md      # SEO 内容 (2.1KB)
└── config.json     # 配置文件
```

---

## 🚀 第一步：部署上线 (3 选 1)

### 方案 A: GitHub Pages (推荐 ⭐)

```bash
# 1. 初始化 git 仓库
cd /root/.openclaw/workspace/game_sites/horrorvale
git init
git add .
git commit -m "Initial commit: HorrorVale game site"

# 2. 创建 GitHub 仓库并推送
# 访问 https://github.com/new
# 仓库名：horrorvale-game
# 然后执行：
git remote add origin https://github.com/YOUR_USERNAME/horrorvale-game.git
git branch -M main
git push -u origin main

# 3. 启用 GitHub Pages
# Settings → Pages → Source: main branch → Save
# 访问：https://YOUR_USERNAME.github.io/horrorvale-game/
```

**优点：** 免费、快速、自带 HTTPS
**缺点：** 域名较长

---

### 方案 B: Vercel

```bash
# 1. 安装 Vercel CLI
npm install -g vercel

# 2. 部署
cd /root/.openclaw/workspace/game_sites/horrorvale
vercel --prod

# 3. 按提示操作
# - 登录 Vercel 账号
# - 确认部署配置
# - 获得域名：https://horrorvale-game.vercel.app
```

**优点：** 自动 HTTPS、全球 CDN、自定义域名免费
**缺点：** 需要 Vercel 账号

---

### 方案 C: Netlify

```bash
# 1. 安装 Netlify CLI
npm install -g netlify-cli

# 2. 部署
cd /root/.openclaw/workspace/game_sites/horrorvale
netlify deploy --prod

# 3. 按提示操作
# 获得域名：https://horrorvale-game.netlify.app
```

**优点：** 拖拽部署、表单功能、自动 HTTPS
**缺点：** 需要 Netlify 账号

---

## 🔍 第二步：SEO 优化

### 提交到搜索引擎

**Google Search Console:**
```
1. 访问 https://search.google.com/search-console
2. 添加网站域名
3. 验证所有权 (上传 HTML 文件或 DNS 记录)
4. 提交 Sitemap (后续可添加 sitemap.xml)
5. 请求索引：URL Inspection → Request Indexing
```

**Bing Webmaster Tools:**
```
1. 访问 https://www.bing.com/webmasters
2. 添加网站
3. 提交 URL
```

### 添加 Google Analytics

```html
<!-- 在 index.html 的 </head> 前添加 -->
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

---

## 🔗 第三步：外链建设 (月均 10-20 条)

### 高权重外链来源

| 平台 | 策略 | 预计 DA |
|------|------|--------|
| **Reddit** | r/horrorgaming 分享心得 | 90+ |
| **itch.io** | 发布游戏评论带链接 | 80+ |
| **GameDev.net** | 论坛签名/帖子 | 70+ |
| **Steam Community** | 讨论区分享 | 90+ |
| **Twitter/X** | 标签 #indiegame #horrorgame | 90+ |
| **Pinterest** | 创建游戏截图 Pin | 90+ |

### 外链建设模板

**Reddit 发帖模板:**
```
标题：[分享] 发现一个超棒的恐怖游戏 HorrorVale，免费在线玩！

内容：
最近发现了一个叫 HorrorVale 的恐怖游戏，画面和玩法都很不错！
关键是免费直接在浏览器玩，不用下载。

链接：https://your-domain.com

有人玩过吗？来聊聊感受！
```

**论坛签名:**
```
--
[HorrorVale](https://your-domain.com) - 免费在线恐怖游戏
```

---

## 📊 第四步：数据监控

### 关键指标

| 指标 | 目标 | 工具 |
|------|------|------|
| 日活用户 (DAU) | 100+ /月 | Google Analytics |
| 自然搜索流量 | 50%+ | Search Console |
| 外链数量 | 10-20 条/月 | Ahrefs/Semrush |
| 关键词排名 | 前 10 | Google Search |
| 跳出率 | <60% | Google Analytics |

### 每周检查清单

- [ ] 查看 Google Analytics 流量数据
- [ ] 检查 Search Console 索引状态
- [ ] 新增 2-3 条外链
- [ ] 回复用户评论/反馈
- [ ] 更新游戏内容 (如有新版本)

---

## 🎯 成功要素

### ✅ 做对的事

1. **选词准确** - 新词 + 上升趋势
2. **内容优质** - 围绕关键词写透
3. **外链自然** - 质>量，月均 10-20 条
4. **持续优化** - 根据数据调整

### ❌ 避免的坑

1. **不要堆砌关键词** - 会被 Google 惩罚
2. **不要买外链** - 质量差的外链有害
3. **不要频繁改版** - 影响 SEO 排名
4. **不要忽视移动端** - 确保响应式设计

---

## 💰 变现方式

| 方式 | 预计收入 | 难度 |
|------|----------|------|
| Google AdSense | $50-500/月 | ⭐⭐ |
| 联盟营销 | $100-1000/月 | ⭐⭐⭐ |
| 捐赠 (Buy Me a Coffee) | $20-200/月 | ⭐ |
| 高级版游戏 | $200-2000/月 | ⭐⭐⭐⭐ |

---

## 📅 时间规划

| 阶段 | 时间 | 任务 |
|------|------|------|
| **第 1 周** | Day 1-7 | 部署上线 + 提交搜索引擎 |
| **第 2-4 周** | Day 8-30 | 建设 10-20 条外链 |
| **第 2-3 月** | Month 2-3 | 观察流量，优化内容 |
| **第 4 月+** | Month 4+ | 规模化 (复制模式) |

---

_创建时间：2026-02-25_
_项目：HorrorVale 游戏站_
