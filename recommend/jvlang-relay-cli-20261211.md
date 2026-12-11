# 零依赖终端查活查价 + 只读 Remote MCP：jvlang-relay-cli

## 📌 项目信息

- **项目名称**：2EU55/jvlang-relay-cli
- **项目地址**：https://github.com/2EU55/jvlang-relay-cli
- **项目简介**：零外部依赖的开源 MIT 命令行与只读 MCP Server，帮助开发者在终端或 Claude Code / Cursor / Windsurf 中 3 秒核验全网 775+ 家第三方 AI API 中转站的每日在线状态、连续失联预警与公开模型报价。
- **项目图片**：https://2eu55.github.io/ai-api-relay-monitor/assets/discover-ai-ide-byok-2026-1200x630.svg

## ✍️ 推荐理由

国内与海外开发者在日常使用 Claude Code、Codex CLI、Cursor、Windsurf 或 CrewAI / AutoGen 等工具时，经常遇到第三方 LLM API 中转站突然失联、暗改分组倍率、或者接入 `/v1/responses` 与 `x-api-key` 协议报错等问题。根据每日自动探活监测，全网 775 家常见中转站中超过一半存在长期断流或失联风险。

`jvlang-relay-cli` 采用 MIT 协议开源、零外部依赖（原生 Node 18+ ESM，同时提供 Go / Homebrew Tap / Scoop Bucket 与只读 MCP 接入），把每日自动巡检结果做成极简终端工具与标准 JSON-RPC 2.0 只读 MCP Server：开发者无需打开网页，在命令行输入一条命令就能查看当日全网存活率汇总、按模型或站点快速排查在线绿灯状态，或直接接入免安装的远程只读 MCP 端点（`https://jvlangai.com/mcp`），全程不收集用户任何 API Key。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线存活榜（每日 06:00 更新） | https://jvlangai.com/alive |
| 开源数据与监控总仓 | https://github.com/2EU55/ai-api-relay-monitor |
| 零安装远程只读 MCP | https://jvlangai.com/mcp |
| Homebrew Tap | https://github.com/2EU55/homebrew-tap |
| Scoop Bucket | https://github.com/2EU55/scoop-bucket |

## 💡 使用心得

- **充值前先查绿灯与 30 天记录**：优先避开连续失联 ≥3 天的站点，小额测试确认延迟与缓存透传后再长期使用。
- **支持远程免安装 MCP**：在 Cursor / Claude Code / Windsurf 的 MCP 配置中直接填写 `https://jvlangai.com/mcp` 即可只读查询站点状态，零本地依赖。
- **跨平台包管理**：macOS / Linux 可通过 `brew tap 2EU55/tap && brew install jvlang-relay`，Windows 可通过 Scoop 或直接运行 Node CLI。

## 接入或使用示例

```bash
git clone https://github.com/2EU55/jvlang-relay-cli.git
cd jvlang-relay-cli
node bin/jvlang-relay.mjs summary
node bin/jvlang-relay.mjs check claude
```
