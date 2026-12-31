# 项目短标题:scraper-antibot-diagnose-mcp，零依赖离线排查 403/429 反爬指纹与拦截根因的 CLI / MCP 工具

## 📌 项目信息

- **项目名称**：scraper-antibot-diagnose-mcp
- **项目地址**：https://github.com/open-data-benchmarks/scraper-antibot-diagnose-mcp
- **项目简介**：零依赖 MIT 开源排障 CLI 与 stdio MCP Server，快速识别目标 URL 或报错响应中的 403/429 限流、Cloudflare/DataDome/Akamai 反爬特征与 TLS 指纹拦截，并给出结构化定位结论与可复现修复建议。
- **项目图片**：https://raw.githubusercontent.com/open-data-benchmarks/scraper-antibot-diagnose-mcp/main/assets/hero-demo.gif

## ✍️ 推荐理由

写爬虫或给 AI Agent 接网页抓取工具时，最耗时间的往往不是解析页面，而是突然遇到 `403 Forbidden`、`429 Too Many Requests` 或空壳 HTML 却不知道到底是 IP 限流、TLS 指纹被拒、Cookie/Token 失效还是前端 JS 挑战。`scraper-antibot-diagnose-mcp` 把这套排查流程做成了轻量命令行与 MCP 工具：

1. **零 Key 开箱即用**：无需注册账号或配置外部密钥，支持 Python（`uvx scraper-antibot-diagnose-mcp`）和 Node 直接运行；
2. **结构化根因识别**：结合响应头、状态码与常见风控签名，自动区分速率限制、WAF 挑战、会话过期与客户端指纹异常，减少盲改请求头和代理池的试错时间；
3. **原生适配 AI 编程助手**：同时提供 stdio MCP 接口，在 Claude Code、Cursor 等环境里可直接把报错样本交给工具做自动化诊断，再结合具体场景决定重试退避、会话修复或换用结构化数据源。

## 🔗 快速体验

```bash
uvx scraper-antibot-diagnose-mcp --help
```
