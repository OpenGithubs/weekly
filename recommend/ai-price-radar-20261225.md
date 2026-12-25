# 项目短标题:AI Price Memory，开源 AI 订阅比价与 API 中转站「鹈鹕测智」雷达

## 📌 项目信息

- **项目名称**：AI Price Memory（ai_price_radar）
- **项目地址**：https://github.com/BeterXie/ai_price_radar
- **项目简介**：聚合 1,055+ 公开店铺的 4.3 万+ 条 ChatGPT / Claude / Gemini / Cursor 实时报价，并对 35+ API 中转站每小时实测可用率、Prompt Cache 命中率与「鹈鹕骑自行车」SVG 画作。
- **项目图片**：https://raw.githubusercontent.com/BeterXie/ai_price_radar/main/docs/screenshots/01-homepage.png

## ✍️ 推荐理由

现在选购 AI 订阅或接入第三方 API 中转站时，最常见的两个坑是“低价体验号/号池冒充月付订阅”和“中转站表面倍率低但悄悄降智或丢缓存”。AI Price Memory 把这些分散的信息做成了开源可核验的公开雷达：

1. **交付形态解耦与可比最低价**：区分标准订阅、官方直充、成品号、半成品号、共享号池与短期体验号，主最低价只取同口径有货正常报价，并自动标注异常低价与 90 天走势；
2. **纯客观店铺信号**：展示店铺收录天数、报价存活中位数、近 30 天上新/下架与调价频次，不合成黑盒主观分；
3. **API 中转站每小时实测与「鹈鹕测智」**：实时统计 7 天可用率、首字延迟 P50、24h Prompt Cache 重复输入缓存命中率，并每小时让模型绘制「鹈鹕骑自行车」SVG 2D 动画供沙箱回看；
4. **开放数据与内置 MCP Server**：提供免登录 Atom 降价订阅、只读 REST API、RFC 不可变静态快照（`/.well-known/price-radar.json`）以及零依赖只读 MCP Server，MIT 协议支持 Docker 一键自部署。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线站点 | https://ai.pricememo.cn/ |
| 中转站「鹈鹕测智」 | https://ai.pricememo.cn/relays |
| 降价榜 | https://ai.pricememo.cn/alerts?view=drops |
| 开发者 API / Agent 快照 | https://ai.pricememo.cn/developers |
| 只读 MCP Server | https://github.com/BeterXie/ai_price_radar/tree/main/packages/mcp-server |

## 🖼️ 项目图片

![AI Price Memory 首页走势与实时报价](https://raw.githubusercontent.com/BeterXie/ai_price_radar/main/docs/screenshots/01-homepage.png)

![AI Price Memory API 中转站监控与鹈鹕测智](https://raw.githubusercontent.com/BeterXie/ai_price_radar/main/docs/screenshots/03-relay-pelican-monitor.png)

## 💡 使用心得

我是项目作者。本站不参与交易、不收款、不做商家背书，只整理公开可核验的数据与自动化探活指标；除网页免登录直接查外，也推荐开发者直接接只读快照或内置 MCP Server 查实时行情。

## 接入或使用示例

```bash
# 1. Docker Compose 本地自托管
git clone https://github.com/BeterXie/ai_price_radar.git
cd ai_price_radar && cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build -d

# 2. 运行内置只读 MCP Server（支持 Claude Desktop / Cursor / Codex）
node packages/mcp-server/src/index.mjs
```
