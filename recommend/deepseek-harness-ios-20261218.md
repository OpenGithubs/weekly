# 在 iPhone 和 iPad 应用里运行 DeepSeek Harness：dsh-ios-runtime

## 📌 项目信息

- **项目名称**：surpaimb/deepseek-harness-ios
- **项目地址**：https://github.com/surpaimb/deepseek-harness-ios
- **项目简介**：面向 iOS 和 iPadOS 的独立开源 Swift SDK，把 DeepSeek Harness 嵌入 App 进程，支持流式会话、工具审批和重启续聊。
- **项目图片**：[iPhone 模拟器中的首轮对话](https://github.com/user-attachments/assets/d8250faf-b3e7-456d-98ef-37f7f6b2296c)

## ✍️ 推荐理由

假设用户在 iPad 上整理读书笔记，关掉应用，第二天再打开。聊天列表可以从本地数据库恢复，下一轮请求还能带上前一天讨论的内容吗？

dsh-ios-runtime 将 DeepSeek Harness 与 NodeMobile 一起打包进 App。DSH 在应用内管理会话和工作区，宿主保留自己的界面、账号体系和工具审批流程。模型推理由宿主配置的服务处理。接入时通过 npm 获取预编译引擎，再用 Xcode 添加本地 Swift Package。

演示里第一轮约好在松风书店见。App 和模拟模型服务都重启后，第二轮只问「我们约在哪里见面？」模拟服务从请求携带的历史中读出地点。视频时长 26 秒，使用 iPhone 模拟器、预设消息和模拟模型，启动等待加速 10 倍。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [中文接入教程](https://github.com/surpaimb/deepseek-harness-ios/blob/v0.3.0-rc.2/docs/ios-quickstart-zh.md) · [English quickstart](https://github.com/surpaimb/deepseek-harness-ios/blob/v0.3.0-rc.2/docs/ios-quickstart-en.md) |
| 演示地址 | [26 秒会话恢复实录](https://github.com/user-attachments/assets/622e0a6f-2bf6-4163-a348-0c0aa252bb48) |
| 相关讨论 | [Swift Forums](https://forums.swift.org/t/dsh-ios-runtime-a-swift-interface-for-running-deepseek-harness-in-ios-and-ipados-apps/91824) |
| 上游项目 | [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) |

## 🖼️ 项目图片

<img width="340" alt="iPhone 模拟器上的首轮对话，使用模拟模型" src="https://github.com/user-attachments/assets/d8250faf-b3e7-456d-98ef-37f7f6b2296c" />

## 💡 使用心得

精简的 SwiftUI 教程用固定回复，可以在 Apple Silicon Mac 上用模拟器验证，无需 API Key。第一次等到 `New session · end_turn`，从 Xcode 停止 App，保留数据再启动。第二次应显示 `Resumed · end_turn`。如果仍显示 `New session`，先检查保存的会话 ID 是否还在。

## 接入示例

以下命令在新的 SwiftUI 宿主工程目录中执行，固定使用 SDK 候选版 `0.3.0-rc.2`。

```sh
npm install --save-exact dsh-ios-runtime@0.3.0-rc.2
./node_modules/.bin/dsh-ios-runtime prepare
```

在 Xcode 中添加本地包 `node_modules/dsh-ios-runtime/SDK`，选择 `DSHLocalRuntime`。模拟服务的启动方式和两个 Swift 示例文件见[中文教程](https://github.com/surpaimb/deepseek-harness-ios/blob/v0.3.0-rc.2/docs/ios-quickstart-zh.md)。
