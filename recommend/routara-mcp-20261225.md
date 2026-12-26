# Routara MCP · 从一段运费函数学会验证 MCP 工具

## 项目信息

- **项目名称**　routara-mcp
- **项目地址**　https://github.com/36412749-collab/routara-mcp
- **项目简介**　用 TypeScript 编写的本地 MCP 服务，给 Cline、Cursor 等客户端提供模型查询、对话、图片生成、视频生成和进度查询五个工具。

## 推荐理由

我们是项目维护方。调试 MCP 时，最容易混在一起的是三个问题。进程启动了吗？客户端能看到哪些工具？模型真的收到了预期的参数吗？

仓库的例子把这三步分开。先让一个真实的 MCP 子进程和本机模拟接口对话。再给它一句带有判断条件的题目。满 50 元免邮，哪个输入能暴露 `total > 50` 的问题？模拟接口能检查请求里有没有带上这道题，回答本身是预设的。这样可以单独验证参数传递，不用购买模型额度。

## 相关链接

| 类型 | 地址 |
| --- | --- |
| 中文教程 | [在 Cline 里验证工具和账号](https://github.com/36412749-collab/routara-mcp/blob/main/examples/cline/README.zh-CN.md) |
| 可执行示例 | [check.mjs](https://github.com/36412749-collab/routara-mcp/blob/main/examples/cline/check.mjs) |
| 测试记录 | [为什么模型列表停在 200 项](https://github.com/36412749-collab/routara-mcp/discussions/3) |

## 项目图片

![Cline 中的工具配置示意](https://github.com/user-attachments/assets/9de2f531-3ff7-47ee-8a81-2bff0a8f9a2f)

## 使用心得

当返回的模型数正好等于上限时，可以多看一眼 `truncated`。我们让模拟接口返回 201 个 ID，用 1.0.2 版测试时得到 200 个 ID 和 `truncated=true`。如果只检查第一项和总数，最后一项消失就很难被发现。

## 使用示例

安装 Git、Node.js 22 或更高版本和 npm 后，在空目录运行下面的命令。

```sh
git clone --depth 1 https://github.com/36412749-collab/routara-mcp.git
cd routara-mcp/examples/cline
npm ci --ignore-scripts
node check.mjs
```

下载仓库和安装依赖需要联网。最后一行只连接本机，无需真实账号或密钥。连接器使用 MIT 许可。在线调用模型生成内容需要 Routara API 密钥，费用按用量计算。

