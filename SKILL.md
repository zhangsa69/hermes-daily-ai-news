---
name: daily-ai-news
description: "每日AI新闻自动采集→筛选→改写→配图→多平台发布完整流水线"
version: "1.0.0"
author: "zhangsa69"
platforms: [linux]
metadata:
  hermes:
    tags: [ai-news, automation, social-media, publishing, cron]
    category: productivity
---

# 每日AI新闻自动发布 — Ubuntu 完整作业指导书

> 在纯 Ubuntu 上跑 Hermes Agent，每天自动采集国际 AI 新闻 → 改写中文 → 多平台发布。

---

## 一、环境准备

### 1.1 安装 Google Chrome

```bash
# 下载并安装 Chrome
wget -q -O /tmp/chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt update && sudo apt install -y /tmp/chrome.deb

# 验证
google-chrome --version
```

### 1.2 安装 autocli（Linux 版）

```bash
curl -fsSL https://raw.githubusercontent.com/nashsu/AutoCLI/main/scripts/install.sh | sh

# 验证
autocli --version
autocli doctor
```

### 1.3 安装 xurl（X/Twitter 官方 CLI）

```bash
curl -fsSL https://raw.githubusercontent.com/xdevplatform/xurl/main/install.sh | bash

# 验证
xurl version
```

### 1.4 可选：安装 Hermes Tweet（Hermes 原生 X/Twitter 插件）

如果你希望在 Hermes Agent 内直接搜索 tweets、读取 replies、监控 X 关键词、导出 followers，或在确认后发布 tweets/replies/DMs，可以安装 Hermes Tweet 作为 X/Twitter 步骤的 Hermes 原生插件：

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

设置 `XQUIK_API_KEY` 后，先让 Hermes 调用 `tweet_explore` 查找可用的 `/api/v1/...` 路径。无人值守定时任务建议只用 `tweet_read` 做搜索、趋势和账号检查；发布 tweets、replies 或 DMs 前再显式启用 action 工具，并保留人工确认。

### 1.5 安装 blogwatcher-cli（RSS 监控）

```bash
# Linux amd64
curl -sL https://github.com/JulienTant/blogwatcher-cli/releases/latest/download/blogwatcher-cli_linux_amd64.tar.gz | sudo tar xz -C /usr/local/bin blogwatcher-cli

# 验证
blogwatcher-cli --help
```

---

## 二、Chrome 登录清单（**一次性，手动完成**）

在 Ubuntu 桌面环境打开 Chrome，逐个登录以下网站：

| 平台 | 网址 | 登录方式 | 用途 |
|------|------|----------|------|
| 小红书 | xiaohongshu.com | 扫码 | 发布笔记 |
| 微博 | weibo.com | 扫码 | 读取热搜/发布 |
| 即刻 | web.okjike.com | 扫码 | 发动态 |
| B站 | bilibili.com | 扫码 | 发动态 |
| 即梦 | jimeng.jianying.com | 抖音扫码 | AI 生图 |
| Twitter/X | x.com | 账号密码 | 发推（备选） |
| 知乎 | zhihu.com | 扫码 | 读取热榜 |

> **重要：** 登录完不要清 cookie，Chrome 关掉即可。autocli 会自动复用。

---

## 三、X/Twitter API 认证（xurl 专用）

> 如果只用 autocli 发 Twitter 可以跳过。但推荐配置 xurl，比浏览器自动化更稳定。

```bash
# 1. 去 https://developer.x.com/en/portal/dashboard 创建 App
#    - App 类型选 "Web app, automated app or bot"
#    - Redirect URI 填 http://localhost:8080/callback
#    - 拿到 Client ID 和 Client Secret

# 2. 注册 App（替换 YOUR_CLIENT_ID / YOUR_CLIENT_SECRET）
xurl auth apps add my-app --client-id YOUR_CLIENT_ID --client-secret YOUR_CLIENT_SECRET

# 3. OAuth 认证（会弹出浏览器）
xurl auth oauth2 --app my-app

# 4. 设为默认
xurl auth default my-app

# 5. 验证
xurl whoami
```

---

## 四、RSS 源配置（blogwatcher）

```bash
# 添加 RSS 源
blogwatcher-cli add "TechCrunch AI" https://techcrunch.com/category/artificial-intelligence/feed/
blogwatcher-cli add "The Verge" https://www.theverge.com/rss/index.xml
blogwatcher-cli add "Wired AI" https://www.wired.com/feed/tag/ai/latest/rss
blogwatcher-cli add "MIT Tech Review" https://www.technologyreview.com/feed/
blogwatcher-cli add "Ars Technica" https://feeds.arstechnica.com/arstechnica/index

# 测试扫描
blogwatcher-cli scan
blogwatcher-cli articles
```

---

## 五、逐项功能测试（跑通再设定时）

### 5.1 新闻采集测试

```bash
# HN 技术热点
autocli hackernews top --limit 10 --format json

# DevTo AI 标签
autocli devto tag --tag ai --limit 10 --format json

# RSS 扫描
blogwatcher-cli scan && blogwatcher-cli articles
```

### 5.2 发布测试

```bash
# Twitter/X（Hermes Tweet，可选）
# 安装并配置 XQUIK_API_KEY 后，在 Hermes 中要求 agent 使用 tweet_action 发布已确认的 tweet。

# Twitter（xurl）
xurl post "测试：Hermes 每日AI新闻即将上线 🚀"

# 小红书
autocli xiaohongshu publish --title "测试标题" --content "测试内容"

# 即刻
autocli jike create --text "测试动态"

# 微博
autocli weibo search "AI" --limit 3 --format json
# 先确认有没有写命令：autocli weibo --help
```

### 5.3 配图测试

```bash
autocli jimeng generate --prompt "futuristic AI news illustration, clean tech style"
```

---

## 六、创建定时任务

在 Hermes 对话中执行：

```
cronjob create \
  --name "每日AI新闻" \
  --schedule "0 9 * * *" \
  --deliver "feishu" \
  --prompt "执行每日AI新闻流水线，完整流程见下方。"
```

### 完整 Cron Prompt（给 Hermes 的任务指令）

```
你是AI新闻编辑，北京时间每天早上9点执行以下流程：

## 第一步：采集新闻

同时从以下来源拉取最新内容：

1. `autocli hackernews top --limit 15 --format json` — HN 技术热点
2. `autocli devto tag --tag ai --limit 10 --format json` — DevTo AI 标签
3. `blogwatcher-cli scan` 然后 `blogwatcher-cli articles` — RSS 订阅源

将所有结果汇总，用 LLM 筛选出与 AI/LLM/AGI 相关的新闻。

## 第二步：筛选排序

从采集结果中：
- 按热度+影响力+新鲜度打分
- 同一事件不同来源去重
- 挑出 **Top 3** 最重要/最有趣的新闻
- 输出每条新闻的：标题、原文链接、关键信息点

## 第三步：文章改写

对每条 Top 3 新闻，改写成一篇中文文章：
- 标题吸引眼球但不标题党
- 正文 300-500 字，通俗易懂，说人话
- 结尾加一句互动引导（"你怎么看？评论区聊聊"）
- 用 humanizer skill 去除 AI 痕迹

## 第四步：配图生成

为每篇文章用即梦生成配图：
```bash
autocli jimeng generate --prompt "根据文章主题生成英文prompt"
```

## 第五步：多平台发布

按顺序发布，每条间隔 30 秒：

1. **X/Twitter**（Hermes Tweet / xurl / autocli 三选一，发布前确认）：
   - 如果已安装 Hermes Tweet，先用 `tweet_explore` 找到发 tweet 的 catalog path，再用 `tweet_action` 发布已确认的 tweet。
   - 如果使用无人值守 cron，保持 `HERMES_TWEET_ENABLE_ACTIONS=false`，先把推文草稿发回飞书确认。
   ```bash
   xurl post "文章标题 + 摘要 + 链接"
   ```

2. **小红书**：
   ```bash
   autocli xiaohongshu publish --title "标题" --content "正文内容"
   ```

3. **即刻**：
   ```bash
   autocli jike create --text "标题 + 摘要"
   ```

## 第六步：生成日报

发回飞书，包含：
- 今日 3 条新闻摘要
- 各平台发布状态
- 原文链接

## 注意事项
- 如果某个平台发布失败，记录原因，继续发下一个，不要阻塞整体流程
- 文章风格：中文互联网口语风格，像朋友聊天，不要官方腔
- 每天最多发 3 条，宁可少发不要滥发
```

---

## 七、飞书接收日报

Cron 任务的 `--deliver "feishu"` 会每天把执行结果发到你的飞书对话里。

如果你想在执行前看一眼再确认，可以改成两段式：
1. Cron 任务生成内容 → 发飞书给你审
2. 你确认后在飞书回复"发" → 触发发布

---

## 八、常见故障排查

| 问题 | 解决 |
|------|------|
| autocli 报 `Chrome is not running` | Chrome 是否已安装？`google-chrome --version` |
| autocli 报 `Failed to fetch` | Chrome 里没登录目标网站，打开网站登录一次 |
| xurl 报 auth 错误 | `xurl auth status` 检查，重新 `xurl auth oauth2 --app my-app` |
| blogwatcher 扫不出新文章 | `blogwatcher-cli blogs` 检查源是否正常 |
| 小红书发布失败 | 可能是风控，内容里减少营销词和链接 |
| jimeng 生图失败 | 先手动打开 jimeng.jianying.com 确认登录态有效 |

---

## 九、延伸优化（跑通基础版后）

- [ ] 接入更多 RSS 源（Reuters、Bloomberg 的 RSS）
- [ ] 加知乎热榜作为中文补充
- [ ] 用 ComfyUI 替代即梦生图（质量更高）
- [ ] 加微信公众号发布（需浏览器自动化）
- [ ] 加数据统计：各平台阅读量/互动量
- [ ] A/B 测试不同发布时间
