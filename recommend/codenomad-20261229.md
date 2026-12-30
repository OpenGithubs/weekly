# CodeNomad：零 Electron 的 Rust 原生 OpenCode V2 多代理工作区

## 📌 项目信息

- **项目名称**：NeuralNomadsAI/CodeNomad（MIT 开源）
- **项目地址**：https://github.com/NeuralNomadsAI/CodeNomad
- **项目简介**：面向 OpenCode V2 的原生跨平台工作区（v2.1.2），基于 Rust/Rune 构建，支持多项目并行会话、递归多代理 Missions、Git worktrees 隔离与 Android/iOS HTTPS 加密远程控制。
- **项目图片**：https://raw.githubusercontent.com/NeuralNomadsAI/CodeNomad/main/docs/screenshots/codenomad-2.0-tour.gif

## ✍️ 推荐理由

日常在多个仓库里并行跑 OpenCode 代理时，切终端、盯权限弹窗和 Electron 客户端的内存开销很快会成为瓶颈。我分享 CodeNomad 2.1，它用 Rust 与 Rune 原生 UI 替代了 Electron，采用零插件直连 OpenCode V2 架构，同时提供桌面端、Web 端与原生 Android/iOS 客户端。

在实际开发流程中，你可以把每个任务放进独立的 Git worktree，用 Missions 编排子代理并在标签页内直接预览前端效果；离开工位时，手机端通过 HTTPS 证书配对即可继续审批与发指令，支持简体中文等 11 种界面语言。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 官网与文档 | https://neuralnomadsai.org/ |
| 2.1 架构与基准测试 | https://neuralnomadsai.org/blog/codenomad-2-1-zero-plugin-architecture-and-benchmarks/ |
| 客户端对比 | https://neuralnomadsai.org/compare/opencode-clients-2026/ |

## 🖼️ 项目图片

![CodeNomad 界面预览](https://raw.githubusercontent.com/NeuralNomadsAI/CodeNomad/main/docs/screenshots/codenomad-2.0-tour.gif)
