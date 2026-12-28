# 项目短标题：Fireworks Graph MCP

## 📌 项目信息

- **项目名称**：TerryHank/fireworks-graph-mcp
- **项目地址**：https://github.com/TerryHank/fireworks-graph-mcp
- **项目简介**：让 AI 助手上传技术图数据，检查几何关系，并取回 SVG、PNG 或离线 HTML。
- **许可**：MIT
- **环境**：Python 3.10+，通过 stdio 接入支持 MCP 的客户端。

## ✍️ 推荐理由

当 AI 助手需要交付一张系统架构图时，最后一个问题往往是文件能否打开、尺寸是否合适、内容有没有传完整。这个项目提供了生成前后的工具接口，调用端负责组织图数据，服务负责渲染、传输和结果校验。

它将图 JSON 上传、图形几何校验、渲染作业和产物下载分开处理。导出格式有 SVG、PNG 与离线 HTML，大文件可分块回传并核对 SHA-256。

当前渲染入口支持 architecture、flowchart、sequence、class、er、state、network、mindmap、timeline、comparison 等模式。为避免任务失控，入口限制图 JSON 不超过 1 MiB、节点数为 1 至 100、画布各边不超过 4096。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 项目说明 | https://github.com/TerryHank/fireworks-graph-mcp |
| 工具实现 | https://github.com/TerryHank/fireworks-graph-mcp/blob/main/src/skill_service/server.py |
| 示例图数据 | https://github.com/TerryHank/fireworks-graph-mcp/tree/main/src/skill_service/vendor/fixtures |
| 维护者的其他工作 | https://terryhank.github.io/terry-hank-lab/ |

## 💡 使用心得

适合将图的内容设计和输出检查分成两步，也适合把结构化图数据接到其他工程任务里。调用端仍需自己组织节点与连线，服务不负责凭空完成技术方案设计。

本推荐按公开源码接口整理，没有将示例图当作客户交付或生产部署证明。

## 接入或使用示例

```bash
uvx --from git+https://github.com/TerryHank/fireworks-graph-mcp.git fireworks-graph-mcp
```

这个命令启动 stdio MCP 服务，应交由 MCP 客户端管理其标准输入输出。

欢迎在项目 Issues 中说明需要哪种图、使用环境和问题输入。本文经项目维护者蒙泰瑞（Terry Hank）授权，由 AI 助手协助整理自荐。
