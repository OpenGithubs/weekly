# Build Your Own RAG：从财报数字找回原表

## 📌 项目信息

- **项目名称**：build-your-own-rag
- **项目地址**：[Hyacehila/build-your-own-rag](https://github.com/Hyacehila/build-your-own-rag)
- **项目简介**：一套中文 Python 教程，用六份公开财报讲解从 PDF 解析、切片、检索到原文回查的实现与取舍。

## ✍️ 推荐理由

检索结果里有了一个数字，还需要看到表头，才能判断它对应哪一年、用的是什么单位。我写这套教程时，从这个问题倒推文档表示应保留哪些信息。示例提供平面文本和结构化切片两条路线，可以用同一组问题观察：丢掉段落与表格的关系后，哪些证据就难找了？

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [数据库存储与结构化回查](https://github.com/Hyacehila/build-your-own-rag/blob/main/tutorials/main/006-databases-and-source-lookup.md) |
| 使用示例 | [金融长文档 RAG](https://github.com/Hyacehila/build-your-own-rag/tree/main/examples/financial-document-rag) |
| 相关讨论 | [本次自荐](https://github.com/OpenGithubs/weekly/issues/251) |

## 🖼️ 项目图片

![从财报解析到检索、回读与评测的流程](https://raw.githubusercontent.com/Hyacehila/build-your-own-rag/main/examples/financial-document-rag/assets/financial-rag-overview.png)

## 💡 使用心得

先挑一道涉及表格的问题，把命中的片段与原始页摆在一起，看看年份、单位和数字能否对应上，再决定要调整解析还是检索。

## 接入或使用示例

在金融长文档示例目录按 README 用 uv 准备环境和公开数据。可以从方案 A 的平面切片和方案 B 的结构化回读开始，比较同一个问题能读到哪些上下文。