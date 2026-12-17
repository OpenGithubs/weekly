# 给编程助手用的游戏开发工具：AI Game Dev Assistant

## 📌 项目信息

- 项目名称：DragonKingIO/ai-game-dev-assistant
- 项目地址：https://github.com/DragonKingIO/ai-game-dev-assistant
- 项目简介：一套开源的 Agent Skill 和 Python 命令行工具，让编程助手导出游戏、检查 WebGL 交互，并按需调用 Google Colab 处理渲染任务。

## ✍️ 推荐理由

改完游戏代码后，开发者还得确认游戏能导出、能启动、能响应操作。项目提供了 Godot 网页导出以及 Three.js、Babylon.js、Phaser 的交互检查流程。仓库按引擎列出了已验证的环境和还需要适配的部分。

需要 GPU 的任务可以交给云端。仓库里的赛车短片《Rainline》有 1,440 帧，使用 Blender Cycles 在 Colab 的 L4 和 T4 上渲染。每 8 帧保存一段，换实例后从第一个缺失的片段继续。片中第 22 秒可以看轮胎扬起的水花，第 40 秒可以看车载视角。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [中文上手指南和引擎支持范围](https://github.com/DragonKingIO/ai-game-dev-assistant/blob/main/README.zh-CN.md) |
| 演示地址 | [60 秒赛车短片《Rainline》](https://dragonkingio.github.io/ai-game-dev-assistant/rainline.html) |

## 接入或使用示例

在 macOS 或 Linux 上准备 Git 和 Python 3.12 或更高版本。克隆仓库后，在根目录执行以下命令，先在本地生成一段破空音效，再查看 Godot 网页导出计划。

```bash
python3 ai-game-studio/scripts/studio.py game-audio --preset whoosh --output flight.wav
python3 ai-game-studio/scripts/studio.py plan godot-web
```

本文为项目维护者自荐。工具采用 MIT 许可。以上示例无需云端账号，实际云端任务需准备相应环境和算力，可能产生费用。
