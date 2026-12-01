# 开源项目推荐｜BrewPage MCP：让 AI Agent 一次调用发布 HTML 页面并拿回分享链接

## 📌 项目信息

- **项目名称**：kochetkov-ma/brewpage-openapi
- **项目地址**：https://github.com/kochetkov-ma/brewpage-openapi
- **项目简介**：BrewPage 发布 API 的 OpenAPI 3.1 规范和 MCP 服务器 `brewpage-mcp`，让 AI Agent 把 HTML、Markdown、多文件静态网站、文件和 JSON 发布出去，拿回 HTTPS 分享链接。
- **项目图片**：https://brewpage.app/og-image.png

## ✍️ 推荐理由

Agent 生成的报告、页面或小网站要发给别人看时，通常得手动复制到 Gist 或拖进某个静态托管平台。BrewPage 把这一步变成一次工具调用：Claude Code、Codex、Gemini CLI、Cursor 等客户端连上 MCP 服务器后，调用 `publish` 就能得到一个公开的 HTTPS 链接，以及一个用于原地更新或删除的管理链接。不需要注册，也不需要 API Key。

仓库里有两部分：OpenAPI 3.1 规范（Apache-2.0）和 TypeScript 编写的 MCP 服务器 `brewpage-mcp`（npm，MIT），当前版本 3.4.1，提供 13 个工具（发布、列表、读取、更新、设置、删除、页面数据、自定义域名等）。也可以不装包，直接连远程 MCP 端点 `https://brewpage.app/mcp`（Streamable HTTP），匿名使用或用免费账号登录。

一个比较有意思的功能是 Page data：发布的 HTML 页面可以保存访客填写的内容（表单、留言、投票、小游戏分数），不需要自己写后端，页面代码里也不放密钥。

说明：托管服务本身是闭源的免费服务，发布的内容有保存期限（发布时设置，免费账号可以更长），不是永久存储。我是作者。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://brewpage.app/llms.txt |
| 演示地址 | https://brewpage.app |
| 视频介绍 | https://youtu.be/CY9RlYiJaSs |
| 其他仓库 | https://www.npmjs.com/package/brewpage-mcp |

## 🖼️ 项目图片

![BrewPage](https://brewpage.app/og-image.png)

## 💡 使用心得

适合把 Agent 的一次性产出（测试报告、数据可视化页面、文档草稿、小型静态站点）快速分享给同事或客户的场景。和 Gist、Netlify Drop 相比，不用登录、不用拖拽，Agent 自己就能完成发布并把链接返回给你。公开内容会进入图库和站点地图；不加命名空间的发布只有拿到链接的人能看到，不会被收录。

## 接入或使用示例

远程端点（无需安装）：

```json
{
  "mcpServers": {
    "brewpage": { "type": "http", "url": "https://brewpage.app/mcp" }
  }
}
```

本地 stdio：

```bash
npx -y brewpage-mcp
```

或者直接用 REST：

```bash
curl -X POST 'https://brewpage.app/api/html' -H 'Content-Type: text/html' --data-binary @page.html
```
