# ServerPilot：让多个 AI Agent 自己领 GPU 卡、排队跑实验，不再撞卡

## 📌 项目信息

- **项目名称**：JinPLu/ServerPilot
- **项目地址**：https://github.com/JinPLu/ServerPilot
- **项目简介**：给 AI 编程 Agent 用的多机 GPU 调度 MCP + 原生 macOS 监控 App：Agent 在授权额度内自己查卡、领卡、提交过夜排队任务并归还，人类一屏看全局并在异常时纠错，MIT 开源。
- **项目图片**：https://raw.githubusercontent.com/JinPLu/ServerPilot/master/docs/assets/serverpilot-workflow-cartoon.png

## ✍️ 推荐理由

我是 ServerPilot 的作者，算是自荐。

现在 Claude Code、Codex、Cursor、Antigravity、OpenCode 这些编程 Agent 已经能自己改代码、跑实验了，但手头同时管着几台 GPU 服务器和集群时，最烦的还是手工 `nvidia-smi` 查空卡、给不同窗口分卡，以及过夜实验一批接一批盯着排。如果直接放手让多个 Agent 各自 SSH 上去抢卡，很容易互相撞卡，或者跑完忘了还。

ServerPilot 把本机 daemon、MCP 服务和原生 macOS 桌面 App 接到同一份状态快照上，让 Agent 自己办卡、人只负责看全局：

1. **多个 Agent 窗口共管算力，不再互相撞卡。** 接入 Claude Code、Codex、Cursor、Antigravity、Gemini CLI 或 OpenCode 后，你可以给每个项目设定可用服务器组和并发卡数上限。Agent 先查空闲容量（不占卡）、配好环境再拿卡，拿到后自动获得 SSH、工作目录与 `CUDA_VISIBLE_DEVICES`，做完或调试中断时按卡归还。
2. **Mac 合盖或断网，过夜队列照常跑完。** 批量提交多组消融实验，支持声明依赖（`after`）和失败重试（`retries`）；远端服务器的轻量队列循环会按顺序自动接续，Mac 离开内网也不中断，重新连上后自动补齐真实耗时、退出码、日志路径与实时进度。
3. **原生 macOS App 一屏看全局，平时不打扰。** 直连裸机用固定只读 SSH 探针（远端无需装任何东西），共享集群（如 Slurm）可通过本地插件接入。所有机器的 GPU/显存/CPU/内存负载、甘特图时间线和排队预览都在一屏里；采集过期、断连或发现外部未知进程一律拒绝分配（fail-closed），真遇到卡死或归属异常时，再由人在 App 里确认归还、取消排队或停止进程。
4. **附带可选小彩蛋：逐卡空闲占卡。** 仅用于你有管理权限的机器，空卡按设定的利用率与显存目标待命；Agent 申请时只让出目标卡、归还后恢复，绝不碰未知或他人正在运行的进程。

项目基于 Python 3.12 与原生 Swift（macOS）开发，全部运行在本机 loopback，不联网上传数据、不托管密码或私钥，目前最新为 v6.2.5。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文说明 | https://github.com/JinPLu/ServerPilot/blob/master/README.zh-CN.md |
| Agent / MCP 接入指南 | https://github.com/JinPLu/ServerPilot/blob/master/docs/AGENT_MCP_zh.md |
| 观测、集群插件与占卡说明 | https://github.com/JinPLu/ServerPilot/blob/master/docs/OBSERVATION_zh.md |
| 更新记录与发布页 | https://github.com/JinPLu/ServerPilot/releases |

## 🖼️ 项目图片

![多台零散 GPU 汇总为可供多个 AI Agent 协作的资源池，由原生 macOS App 统一监控](https://raw.githubusercontent.com/JinPLu/ServerPilot/master/docs/assets/serverpilot-workflow-cartoon.png)

![服务器页：按分组实时对比空闲卡数与 GPU、显存、CPU、内存负载](https://raw.githubusercontent.com/JinPLu/ServerPilot/master/docs/assets/screenshot-servers.png)

![任务页：按服务器分组的甘特图、实时进度上报与离线无人值守队列](https://raw.githubusercontent.com/JinPLu/ServerPilot/master/docs/assets/screenshot-tasks.png)

## 💡 使用心得与目前不足

- **最省心的场景**：晚上让 Agent 把几组消融或评测命令一次性提交到离线队列，合上 Mac 睡觉，第二天打开 App 直接在甘特图里核对每条任务的运行时间、退出码和日志。
- **目前的不足与边界**：
  - 桌面端目前只维护 macOS 原生版本，没有浏览器界面，也未支持 Windows。
  - 定位是单用户本机控制面（仅监听 `127.0.0.1`，无多租户认证），不适合作为多团队共享云调度平台。
  - 离线队列与人工停止远端进程需要目标服务器具备 `python3`（停止进程依赖 Linux `pidfd` 核验身份）。

## 接入或使用示例

```bash
# 1. 安装并启动本机后台服务（需 macOS、Python 3.12+、uv）
git clone https://github.com/JinPLu/ServerPilot.git
cd ServerPilot
uv tool install --force .
serverpilot daemon install --source-root "$PWD"

# 2. 一键接入常用 AI 客户端（支持 codex / claude / cursor / antigravity / gemini / opencode）
serverpilot mcp install --client claude
serverpilot mcp policy --install --client claude

# 3. 打开原生 macOS App 监控全局
open "./ServerPilot.app"
```
