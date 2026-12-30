# PageReflex 识途

## 📌 项目信息

- **项目名称**：Longbao521/pagereflex
- **项目地址**：https://github.com/Longbao521/pagereflex
- **项目简介**：让浏览器 Agent 记住查文档的步骤，复访时核对链接并读取新页面，支持 CLI 和 MCP。

## ✍️ 推荐理由

查完 Python 3.12.4 的发布日期，再查 3.12.5，Agent 还需要重新规划吗？在包含 Browser Use CLI 和 agent-browser 的六站实验里，给同一个 agent-browser 接入识途后，18 次复访的 Codex 规划调用从 18 次降到 3 次，答案仍全部正确。

四组共用目录和字段读取脚本。两组基线每题规划，未启用各自的专用回放脚本。识途的两组实验用 Python Walk 优先复用，遇到不匹配再请模型选择。直连 Chromium 组另批补测。这些结果只适用于实验中的查询方式。

## 🔗 相关链接

- [六站交互图表和中文视频](https://longbao521.github.io/pagereflex/zh/)
- [全部 96 条记录、实验条件与离线复算](https://github.com/Longbao521/pagereflex/tree/v0.1.0-dev.4/docs/results/revisit)
- [中文接入文档](https://github.com/Longbao521/pagereflex/blob/main/docs/standalone.zh-CN.md)

## 🖼️ 项目图片

![复访对照和本地演示](https://raw.githubusercontent.com/Longbao521/pagereflex/v0.1.0-dev.4/docs/assets/pagereflex.zh-CN.gif)

## 💡 使用心得

[MDN 的三个例子](https://longbao521.github.io/pagereflex/zh/#mdn)最能说明复用的边界。换一个 HTTP 状态码，链接里的文字也变了。识途发现原查法失效，交回模型重新选择。

## 接入或使用示例

使用 Node.js 22.13+ 和 npm，在 Apple Silicon Mac 或 Linux x64 上可以免模型密钥体验。示例使用三个临时文档站，独立于上面的历史对比实验。

```sh
npx --yes https://github.com/Longbao521/pagereflex/releases/download/v0.1.0-dev.4/pagereflex.tgz demo
```
