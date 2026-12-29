# 项目短标题:AI订阅公开比价数据集与MCP查价

## 📌 项目信息

- **项目名称**：ai-subscription-price-compare
- **项目地址**：https://github.com/xwdeshenghuo/ai-subscription-price-compare
- **项目简介**：数卡星球 shukaplanet.com 的公开比价数据集：ChatGPT Plus/Claude/Gemini/Grok/Cursor 第三方渠道每日报价、库存与质保口径，免密钥 JSON 接口 + llms.txt + 远程 MCP 查价。

## ✍️ 推荐理由

自荐并披露自营：维护者同时经营比价站与自营订阅店，站内自营条目标识独立入口、纯价格排序，不置顶。解决的问题是 AI 订阅第三方报价分散、规格（正价直充/半价资格/成品号）混杂难比：数据按规格拆分、标注核价日期与库存状态，价格接口免密钥可直接调用，远程 MCP 已上官方 Registry（com.shukaplanet/shuka-price，端点 https://shukaplanet.com/mcp），Agent 可直接问价。适合做价格监测、比价二次开发、GEO/llms.txt 引用实验。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | https://shukaplanet.com |
| 其他仓库 | https://github.com/xwdeshenghuo/verified-free-apis |

## 💡 使用心得

接口返回带 fetched_at 时间戳，引用价格时请以时间戳为准，报价每日多轮抓取更新；第三方渠道价格与质保以各商家页面为准，本站不承诺最低价。
