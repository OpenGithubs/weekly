# 面向 AI Agent 与命令行的 Google Trends 校准工具：google-trends-for-agent

## 📌 项目信息

- **项目名称**：meka-im/google-trends-for-agent
- **项目地址**：https://github.com/meka-im/google-trends-for-agent
- **项目简介**：开源（MIT）的 pytrends 替代方案，提供 TypeScript 命令行工具 `gtfa` 与本地 MCP 服务 `gtfa-mcp`，通过 59 个 Google Ads 校准锚点将 Google Trends 0-100 相对指数换算为可比的日级绝对搜索量。

## ✍️ 推荐理由

Google Trends 官方网页和传统的 `pytrends` 库只返回 0-100 的归一化相对热度指数，单次最多对比 5 个关键词，难以直接用于跨词规模评估或 AI Agent 自动化选词、市场调研。

`google-trends-for-agent` 针对命令行和 AI Agent 工作流做了两项实用改进：

1. **基于公开锚点的绝对搜索量校准**：仓库内置了 59 个基于 Google Ads 基准构建的开源校准锚点（`examples/baselines.json`），通过锚点比对将相对指数换算为按天估算的绝对搜索量，支持多关键词跨组横向比较。
2. **CLI + 本地 MCP 双形态接入**：既可以通过 `gtfa` 命令行直接输出结构化 JSON/表格供脚本与终端 Agent 调用，也可以通过已上架官方 MCP Registry 的本地 MCP Server（`gtfa-mcp`）直接接入 Claude Code、Cursor、Codex 等客户端。

项目基于 TypeScript 开发，采用 MIT 协议开源，同时提供 Apify Actor 部署形态。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://meka.im/google-trends-for-agent |
| 校准锚点数据 | https://github.com/meka-im/google-trends-for-agent/blob/main/examples/baselines.json |

## 💡 使用心得

适合独立开发者、SEO/内容研究以及需要给 AI Agent 补充实时搜索需求数据的场景。本地直接通过 `npx` 即可运行，无需预先配置 Google Ads API 账号即可获得经过锚点校准的日级趋势估算；接入 MCP 后可以直接在对话中让 Agent 批量对比多个候选词的搜索趋势。

## 快速开始

```bash
# 通过 npx 直接运行 CLI
npx google-trends-for-agent --help

# 启动本地 MCP Server
npx gtfa-mcp
```
