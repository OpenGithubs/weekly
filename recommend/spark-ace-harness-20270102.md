# 项目短标题：SparkACEHarness 让小模型离线做表格和写报告

## 📌 项目信息

- **项目名称**：spark-ace-harness
- **项目地址**：https://github.com/XHToken/spark-ace-harness
- **项目简介**：适用于 macOS 和 Windows 的本地 Agent 框架，让小模型调用工具、执行预设脚本，并在交付前检查磁盘上的文件。

## ✍️ 推荐理由

一份表格存到了硬盘，离拿去交差还有多远？SparkACEHarness 把文件检查放进执行流程，又把计算、格式和业务规则放进一套可以重跑的办公测试。

在项目组公布的 OfficeBench V1.1 测试中，Apple M4 Pro（48 GB，Metal）离线运行 Spark-X2.6-1.7B Q4_K_M，20 项任务都交付了有效文件，18 项可直接使用或只需小改，14 项首次通过全部严格检查。想把日常报表交给本地模型的开发者，可以用这套任务检查自己的工作流在哪一步需要人工复核。

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 快速开始 | [本地运行指南](https://github.com/XHToken/spark-ace-harness/tree/68127043f2b8009376147e3a5b7464960e91deeb#quick-start) |
| 测试 | [OfficeBench 数据与复现说明](https://github.com/XHToken/spark-ace-harness/tree/68127043f2b8009376147e3a5b7464960e91deeb/benchmarks/officebench) |

## 🖼️ 项目图片

![项目原图：交付文件检查流程](https://raw.githubusercontent.com/XHToken/spark-ace-harness/68127043f2b8009376147e3a5b7464960e91deeb/docs/assets/readme/pillar-4-delivery.webp)

## 接入或使用示例

按快速开始指南加载本地模型，先用一张已知合计数的表格做汇总。检查输出目录里能否找到并打开报告，再核对合计数、单位和格式。固定的计算步骤可以封装成脚本，交给技能重复调用。
