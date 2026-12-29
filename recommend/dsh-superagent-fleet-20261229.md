# 给 DeepSeek Harness 装上个人助理与跨工具 Markdown 记忆：DSH轻舰队（Superagent Fleet）

## 📌 项目信息

- **项目名称**：geyonder/dsh-superagent-fleet
- **项目地址**：https://github.com/geyonder/dsh-superagent-fleet
- **项目简介**：作者自荐。给 DeepSeek Harness 打造的零外部依赖开源插件——装上个人助理、一句话智能路由和跨工具纯 Markdown 记忆，一个入口管完多个 AI 项目。
- **项目图片**：https://raw.githubusercontent.com/geyonder/dsh-superagent-fleet/main/docs/assets/launchpad-overview.png

## ✍️ 推荐理由

我是 Superagent Fleet（DSH轻舰队）的作者。一个人同时推进七八个项目时，最容易崩的不是模型不够聪明，而是「切窗口太碎、开新窗就失忆、想跨项目查代码又怕 AI 顺手改坏文件」。这款插件专为 DeepSeek 官方开源本地 AI Agent 工作台 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness) 打造，不做大而全的平台，刻意做了几个反主流取舍：

1. **纯 Markdown 记忆，打开就能改，说忘就彻底清**：不装向量库、不跑 Python 服务，零第三方运行时依赖；记忆就是目录里几份限长 Markdown（靠 Node 24 内置 SQLite 做轻量全文检索，删了随时重建）。项目里的 `.memory/` 换 Claude Code、Codex、Cursor 或 Antigravity 打开照样接得上；实测只说 6 个字「帮我把投影关掉」就能自动关联记忆办妥；要求忘掉某件事时，正文、成品到索引全链路清理并拦截复活。
2. **安静克制的个人助理，绝不发早报垃圾**：个人助理按 4 层结构（核心原则、当前待办、按需人物/专题/成品、月度证据）管理上下文；平时空闲先免费查增量，没变化直接跳过（0 消耗）；只在事项真到期或别的项目卡在等你拍板时才弹浏览器桌面通知（可选 1 行 Bark/飞书 Webhook）；半夜脑热想开新坑撞上自己定下的原则时，会先温和提醒刹车、顺手把点子收进灵感池。
3. **只读跨项目调研 + 一句话总入口**：不切窗口就能派只读子代理深入其他项目查代码或核对文档（底层硬锁禁用写工具与终端命令，实测直接抓出预算表里的统计口径误差）；首页一句话借助 DSH 0.4 官方辅助模型自动路由到对应目录并按任务切好模型，手机端也能单手审批。

项目采用 MIT 协议开源，目前最新已发至 `v0.16.0`（原生适配 DSH `0.4.0+`，并同步为 DSH `0.3.0` 用户保留 `0.15.1` 兼容版本），已可在 DSH 内置市场 `dsh-market` 与 1024 Store 搜索安装。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [中文文档索引](https://github.com/geyonder/dsh-superagent-fleet/blob/main/docs/README.md) · [完整上手指南](https://github.com/geyonder/dsh-superagent-fleet/blob/main/docs/guides/getting-started.md) · [设计思路](https://github.com/geyonder/dsh-superagent-fleet/blob/main/docs/guides/philosophy.md) |
| 官方博客 | [舸扬号](https://www.geyonder.com) · [初版设计复盘](https://www.geyonder.com/posts/dsh-superagent-fleet-console) |
| 插件市场 | [1024 Store](https://deepseek1024.com)（或在 DSH 内置 `dsh-market` 搜索 `dsh-superagent-fleet`） |
| 其他仓库 | [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) |

## 🖼️ 项目图片

![Superagent Fleet 主控台全景](https://raw.githubusercontent.com/geyonder/dsh-superagent-fleet/main/docs/assets/launchpad-overview.png)

![一句话智能路由、自动选模型与后台运行演示](https://raw.githubusercontent.com/geyonder/dsh-superagent-fleet/main/docs/assets/smart-routing-demo.gif)

![不切窗口的只读跨项目调研委托实战](https://raw.githubusercontent.com/geyonder/dsh-superagent-fleet/main/docs/assets/memory-scene-d-delegate.gif)

## 💡 使用心得

- **适合人群**：一个人（或极小团队）同时挂着多条项目线，希望把记忆和对话资产留在本地硬盘、不绑定某一家云端服务的人。
- **不侵入团队仓**：默认会在接管目录建 `.memory/` 让记忆跟着项目走；如果协作仓库不想提交这些文件，可以直接开「团队仓无痕模式」（自动写入本地 `.git/info/exclude`，队友完全看不见）或只接管不建目录。
- **主权归人**：所有涉及改代码的操作依然走 DSH 原生会话，个人助理只在你确认后带草稿进框，不代发、不越权。

## 接入或使用示例

### 方式一：安装完整版 DSH 插件

需要 Node.js `^24.22.3` 或 `>= 26.13.1`：

```bash
# DSH 0.4.0+ 用户
dsh plugin --profile web add dsh-superagent-fleet
dsh web

# 仍使用 DSH 0.3.0 的用户请锁定兼容末版
dsh plugin --profile web add dsh-superagent-fleet@0.15.1
```

### 方式二：不用 DSH，单独安装跨工具 `.memory/` 记忆 Skill

适合 Claude Code、Codex、Cursor、WorkBuddy、TRAE、Antigravity 用户，直接把纯 Markdown 记忆协议装进本机全局 Skills 目录：

```bash
git clone https://github.com/geyonder/dsh-superagent-fleet.git
node dsh-superagent-fleet/skills/superagent-fleet-memory/install.mjs --dry-run   # 先预览安装路径
node dsh-superagent-fleet/skills/superagent-fleet-memory/install.mjs             # 一键安装
```
