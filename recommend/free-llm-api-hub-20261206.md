# 免费大模型 API 数据集：Free LLM API Hub

## 📌 项目信息

- **项目名称**：pacocartones/free-llm-api-hub
- **项目地址**：https://github.com/pacocartones/free-llm-api-hub
- **项目简介**：收录 95 家提供免费额度或试用额度的大模型 API 服务商，每条注明核对日期和官方来源，并提供静态 JSON 接口和只读 MCP 服务器。
- **项目图片**：https://raw.githubusercontent.com/pacocartones/free-llm-api-hub/main/assets/banner-light.png

## ✍️ 推荐理由

想用免费额度做原型或学习时，各家的限额、是否要绑卡、是否兼容 OpenAI 接口分散在不同的定价页里，而且经常变动。Free LLM API Hub 把这些信息整理成一份 MIT 协议的数据集（`data/providers.json`）：每家服务商记录免费额度与速率限制、是否需要信用卡、OpenAI 兼容的 base URL，并链接到服务商自己的文档；无法确认的内容会单独标注。

除了 GitHub 上的数据文件，项目还提供：

- 在线浏览站点 freellmapihub.com，可按「无需绑卡」「OpenAI 兼容」等条件筛选；
- 静态 JSON 接口（如 `/api/v1/providers.json`、`/api/v1/no-card.json`），脚本或应用可以直接读取；
- 只读的 MCP 服务器 `free-llm-api-hub-mcp`（npm，stdio），已收录在官方 MCP Registry，AI 编程工具可以直接查询这份数据；
- 更新页和 RSS，跟踪免费额度的变化。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线浏览 | https://freellmapihub.com |
| JSON 接口说明 | https://github.com/pacocartones/free-llm-api-hub/blob/main/docs/api.md |
| 核实方法 | https://github.com/pacocartones/free-llm-api-hub/blob/main/docs/methodology.md |
| MCP 服务器 | https://github.com/pacocartones/free-llm-api-hub/tree/main/packages/mcp |
| RSS | https://freellmapihub.com/feed.xml |

## 💡 使用心得

适合在选型前先缩小范围，比如只看无需绑卡的服务商，或只看兼容 OpenAI SDK 的端点。免费政策变化很快，数据里每条都有核对日期，正式使用前仍建议点进服务商的官方页面再确认一次。

## 接入或使用示例

```bash
# 列出无需绑卡的服务商
curl https://freellmapihub.com/api/v1/no-card.json

# 在 MCP 客户端中启动只读服务器
npx -y free-llm-api-hub-mcp@0.2.1
```
