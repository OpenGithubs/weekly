# 项目短标题：Astron Agent 把 AI 工作流接进现有应用

## 📌 项目信息

- **项目名称**：Astron Agent
- **项目地址**：https://github.com/iflytek/astron-agent
- **项目简介**：在可视化画布上编排模型、知识库和工具，把工作流发布为服务，已有应用可通过 HTTP 调用并用 SSE 接收流式结果。

## ✍️ 推荐理由

给现有系统加一个能查资料、调工具的助手，怎么让前端一边等结果，一边展示已经生成的内容？

以内部问答为例，可以先检索知识库，把命中的片段交给模型整理，再发布工作流。应用端用 HTTP 发起请求，通过 SSE 逐段接收结果。

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 使用文档 | [Astron Agent 上手指南](https://github.com/iflytek/astron-agent/blob/main/docs/guide/integration.md) |
| 开源协议 | [Apache-2.0](https://github.com/iflytek/astron-agent/blob/693a8fccb5afc46a5ec76b9ba7dc9410daa18429/LICENSE) |

## 🖼️ 项目图片

![Astron Agent 工作流追踪示例](https://raw.githubusercontent.com/iflytek/astron-agent/693a8fccb5afc46a5ec76b9ba7dc9410daa18429/docs/imgs/langfuse-observability-trace.png)

![Astron Agent 架构](https://raw.githubusercontent.com/iflytek/astron-agent/693a8fccb5afc46a5ec76b9ba7dc9410daa18429/docs/imgs/structure-zh.png)

## 接入或使用示例

[工作流 HTTP 与 SSE 接入示例](https://github.com/iflytek/astron-agent/blob/main/docs/guide/integration.md)

建议先用一条固定问题测试工作流，比较控制台结果和应用端接收到的完整文本。
