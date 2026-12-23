# 项目短标题:Taskade CLI，一条命令把 AI 编程客户端接入 Taskade 的 MCP 服务器

## 📌 项目信息

- **项目名称**：taskade/cli
- **项目地址**：https://github.com/taskade/cli
- **项目简介**：列出本机的 AI 客户端，并把 Claude Code、Codex、Grok Build（原 Cursor）或 VS Code 连接到 Taskade 托管的 MCP 服务器。
- **项目图片**：https://raw.githubusercontent.com/taskade/cli/main/assets/social-preview.png

## ✍️ 推荐理由

Taskade 是一个用于项目、AI 智能体和自动化的工作空间。要连接它的 MCP 服务器，不同的 AI 客户端做法不一样：有的要运行命令，有的要修改 JSON 文件。Taskade CLI 负责完成这一步：

1. `plug` 列出本机的 AI 客户端，以及每个客户端的连接命令，不修改任何内容；
2. `plug <client>` 先显示改动，确认后再执行；
3. Claude Desktop 需要在应用里手动添加，`plug claude-desktop` 只打印操作步骤；
4. `doctor` 检查连接，并说明失败的原因，不修改任何内容。

CLI 采用 MIT 协议，需要 Node.js 18 或更高版本。Taskade 的 MCP 服务器使用 OAuth 登录，适用于所有 Taskade 套餐，包括 Free 套餐。这个托管服务器本身不开源。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://www.taskade.com/docs/mcp |
| npm | https://www.npmjs.com/package/@taskade/cli |
| 其他仓库 | https://github.com/taskade/mcp |

## 🖼️ 项目图片

![Taskade CLI](https://raw.githubusercontent.com/taskade/cli/main/assets/social-preview.png)

## 💡 使用心得

Taskade 团队自荐。适合已经在使用 Taskade，并希望让编程智能体读取和修改其中的项目与任务的人。使用前需要有 Taskade 账号。README 和文档目前是英文。

## 接入或使用示例

```bash
npx @taskade/cli plug                # 列出客户端和连接命令
npx @taskade/cli plug claude-code    # 连接 Claude Code
npx @taskade/cli doctor              # 检查连接
```
