# 零依赖 Python MCP Server，把 Reddit 版规预检与合规运营接入 Claude/Cursor:seedtopic-mcp

## 📌 项目信息

- **项目名称**：Pocketaigc/seedtopic-mcp
- **项目地址**：https://github.com/Pocketaigc/seedtopic-mcp
- **项目简介**：MIT 开源零第三方依赖 Python 3.10+ stdio MCP Server（v0.1.0，7 项工具），将 SeedTopic OpenAPI 3.1 REST API 接入 Claude Desktop、Cursor、Codex 等 AI 客户端，支持免费版规预检、删帖风险评估与带登出态留存核验的 Reddit 发帖/评论自动化。

## ✍️ 推荐理由

很多出海独立开发者和 SaaS 团队在 Reddit 做自然冷启动时，最头疼的不是写内容，而是「登录后自己能看见、退出登录后已被 AutoMod 静默隐藏」却浑然不知。

`seedtopic-mcp` 是 [SeedTopic](https://seedtopic.com/en/home) 官方开源的 MCP Server（v0.1.0，MIT 协议，纯标准库零第三方运行时依赖），把完整的合规发帖前检与订单执行工作流封装成 7 个标准 MCP 工具（`stdio JSON-RPC 2.0 / 2025-03-26`）：

1. **零成本前置版规与 Flair 预检**：在 Agent 起草阶段直接调用 `seedtopic_list_catalog` 与 `seedtopic_preview_order` 拉取目标子版块规则、发帖要求与 3 档删帖风险提示，降低盲发触发 AutoMod 的概率。
2. **登出态公开可见性核验 + 4 档留存自动退分**：下单后系统在登出态验证真实公开可见性，并提供 48h（18 积分）/ 7d（38 积分）/ 14d（68 积分）/ 30d（98 积分）四档留存质保，质保期内符合条件的删帖自动全额退分；主帖订单另提供 24/48/72h 曝光快照。
3. **无订阅按次计费 + 免费品牌诊断**：官网提供免费实时 Reddit 品牌口碑与提及诊断，按需积分包 $18 起无月费订阅。
4. **轻量零依赖、自带离线自检**：单仓 14 文件零第三方依赖，支持 `--self-check`、自动密钥脱敏与 `--print-config claude-desktop`，通过 GitHub Release tag 与 `uvx` 一行启动（含 `SHA256SUMS.txt`）。

> 利益披露：本项目由 SeedTopic 团队开源维护。SeedTopic 为独立软件平台，与 Reddit, Inc. 无任何隶属关系。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 官网首页（英文） | https://seedtopic.com/en/home |
| 官网首页（中文） | https://seedtopic.com/home |
| API 与 MCP 专题页 | https://seedtopic.com/en/features/reddit-marketing-api |
| 公开 OpenAPI 3.1 文档（7 语） | https://seedtopic.com/api-docs |
| Release v0.1.0 | https://github.com/Pocketaigc/seedtopic-mcp/releases/tag/v0.1.0 |
| 官方文档仓 | https://github.com/Pocketaigc/SeedTopic |

## 💡 使用心得

适合已经在使用 Claude Desktop / Cursor / Codex 做产品文档与社区运营自动化的独立开发者：先用零成本的版规预检和风险提示筛掉高危版块，再对幂等写操作（强制 `Idempotency-Key`）开启确认流，能把原本靠人工翻版规、切无痕窗口检查存活的琐碎步骤全部标准化。

## 接入或使用示例

一键拉起（无需手动 clone，当前通过 GitHub tag + `uvx` 分发）：

```bash
uvx --from git+https://github.com/Pocketaigc/seedtopic-mcp@v0.1.0 seedtopic-mcp --self-check
```

在 Claude Desktop / Cursor MCP 配置中添加：

```json
{
  "mcpServers": {
    "seedtopic": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/Pocketaigc/seedtopic-mcp@v0.1.0",
        "seedtopic-mcp"
      ],
      "env": {
        "SEEDTOPIC_API_KEY": "st_live_replace_me"
      }
    }
  }
}
```
