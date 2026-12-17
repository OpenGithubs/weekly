# 让 AI 助手直接拿到网页数据：scrapingrabbit-mcp

## 📌 项目信息

- **项目名称**　scrapingrabbit/scrapingrabbit-mcp（维护者自荐）
- **项目地址**　https://github.com/scrapingrabbit/scrapingrabbit-mcp
- **项目简介**　一个 MCP 服务器，附带同名命令行工具。装好后，Claude Code、Cursor 等 AI 助手可以直接获取 YouTube 字幕、TikTok 和 Instagram 主页、Amazon 商品、Google 搜索和地图结果等公开网页数据，返回 JSON。

## ✍️ 推荐理由

让 AI 助手回答「这个视频讲了什么」「这款商品评价怎么样」「这个关键词大家都在搜什么」时，它自己打不开这些网页，只能靠猜或让你手动复制。自己写爬虫又要处理代理、重试和页面解析。

这个 MCP 服务器把这些数据变成助手可以直接调用的工具：在对话里提问，助手调用对应工具，拿到结构化 JSON 后再回答。同一个 npm 包还带一个 `scrapingrabbit` 命令行工具，调用的是同一批接口，方便在脚本里使用或先手动试一下。

项目采用 MIT 许可证，已发布到 npm 和官方 MCP Registry（`io.github.scrapingrabbit/scrapingrabbit-mcp`）。数据来自 ScrapingRabbit 的托管 API，需要 API key：注册一次性赠送 1,000 积分，无需信用卡，失败的请求不扣费，之后按套餐付费，见[价格页](https://scrapingrabbit.com/pricing)。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 安装说明 | [README](https://github.com/scrapingrabbit/scrapingrabbit-mcp#readme) |
| npm | [scrapingrabbit-mcp](https://www.npmjs.com/package/scrapingrabbit-mcp) |
| 在线文档 | [scrapingrabbit.com/docs](https://scrapingrabbit.com/docs) |
| 其他仓库 | [scrapingrabbit-skills](https://github.com/scrapingrabbit/scrapingrabbit-skills)（同一 API 的 Agent Skill） |

## 💡 使用心得

在 Claude Code 里添加：

```bash
claude mcp add scrapingrabbit --env SCRAPINGRABBIT_API_KEY=sr_live_your_key -- npx -y scrapingrabbit-mcp
```

也可以先用命令行试一下。`scrapingrabbit list` 会列出全部 140 多个接口和参数。我用它查了「网页抓取」的 Google 搜索联想词：

```bash
scrapingrabbit google_autocomplete --query "网页抓取" --fields data
```

大约 6 秒返回 7 条联想词，前几条是「网页抓取工具」「网页抓取视频」「网页抓取api」「网页抓取skill」，每条带一个相关度分数。助手拿到这份 JSON 后，就可以接着帮你整理选题或关键词。

需要注意两点。它调用的是付费 API，循环大量调用前先看一下每个接口的积分消耗（`scrapingrabbit <接口> --help` 会显示）。另外部分平台偶尔会拦截请求，这时会返回错误而不是编造数据，失败的调用不扣积分。
