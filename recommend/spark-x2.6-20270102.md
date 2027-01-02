# 项目短标题：Spark-X2.6 在本地切换小模型的思考深度

## 📌 项目信息

- **项目名称**：Spark-X2.6
- **项目地址**：https://github.com/XHToken/Spark-X2.6
- **项目简介**：面向端侧部署的 1.7B 和 4B 开源语言模型，支持工具调用和多步任务。4B 版可在 LM Studio 里关闭思考，或选择低、高两档推理强度。

## ✍️ 推荐理由

同一个本地模型，改一句话时希望它快点答，排查代码时又想让它多想一会儿。能自己切换吗？

在 LM Studio 中加载官方 4B Reasoning 配置，关闭 Think 就能直接回答，开启后可选 Low 或 High。可以拿同一道代码题比较三次输出，分别记录耗时和测试通过情况。

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 使用文档 | [Spark-X2.6 上手指南](https://github.com/XHToken/Spark-X2.6#ollama) |
| 开源协议 | [Apache-2.0](https://github.com/XHToken/Spark-X2.6/blob/5f7c9a01fb2e61124e2c8c0464af846883d91122/LICENSE) |

## 🖼️ 项目图片

![项目组公布的 Spark-X2.6-4B 评测对照](https://raw.githubusercontent.com/XHToken/Spark-X2.6/5f7c9a01fb2e61124e2c8c0464af846883d91122/assets/benchmark_spark26_4b.svg)

![项目组公布的 4B 推理吞吐，按设备和上下文长度分组](https://raw.githubusercontent.com/XHToken/Spark-X2.6/5f7c9a01fb2e61124e2c8c0464af846883d91122/assets/edge_inference_sparkx26_4b.svg)

## 接入或使用示例

安装 Ollama 后可运行以下命令：

```sh
ollama run SparkLLM/Spark-X2.6-4B
```

[LM Studio 的 4B 推理配置](https://lmstudio.ai/sparkllm/spark-x2.6-4b-reasoning)

可以用同一个函数和相同的单元测试，比较不同思考设置下的代码输出。
