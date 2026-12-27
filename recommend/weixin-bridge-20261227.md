# 用微信接续电脑上已有的 AI 对话：微信桥

## 📌 项目信息

- **项目名称**：joinwell52-AI/weixin-bridge
- **项目地址**：https://github.com/joinwell52-AI/weixin-bridge
- **项目简介**：微信桥是开源 MCP 工具，可以在个人微信里接着电脑上的 Codex 对话安排任务、查看进度、收发文件。
- **项目图片**：[手机工作台](https://raw.githubusercontent.com/joinwell52-AI/weixin-bridge/main/docs/assets/workspace-mobile-zh.png)

## ✍️ 推荐理由

我是微信桥的维护者。电脑上的 AI 正在跑测试，出门后怎么知道哪几项失败了？微信桥把手机上的消息送到选中的桌面对话。项目文件、开发环境和之前的讨论都留在原来的电脑上，手机只需要微信。

多个项目同时进行时，在微信发送「线路」，按列表里的编号切换对话。在支持桌面队列的 Codex 里，还可以给正在执行的任务补充要求。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [使用手册](https://github.com/joinwell52-AI/weixin-bridge/blob/main/docs/user-manual.md) |
| 演示地址 | [操作演示](https://joinwell52-ai.github.io/weixin-bridge/#demo) |
| 使用实例 | [从报告切换到 Excel 价格表](https://joinwell52-ai.github.io/joinwell52/zh/research/2026-12-19-weixin-bridge-workbench) |

## 🖼️ 项目图片

![微信桥个人工作台](https://raw.githubusercontent.com/joinwell52-AI/weixin-bridge/main/docs/assets/workspace-mobile-zh.png)

## 💡 使用心得

文件已经生成，发送请求却超时了，重新跑一次任务可能重复花费。v0.3.3 把任务和投递分开记录。个人聊天中发送「投递记录」，可以按编号补发原件。原消息也可能已经到达，补发前先检查微信和「我的文件」。

## 接入或使用示例

安装 Node.js 22.13 或更高版本，在电脑上执行 `npm install -g --ignore-scripts weixin-bridge-mcp`。在 Codex 中登记同名的本地 stdio 服务，回到目标对话说「连接微信」，选择个人线路并按提示完成绑定。

电脑需要保持唤醒、联网，Codex 和微信桥也要保持运行。手机工作台和「我的文件」需要可用的 HTTPS 转发入口。
