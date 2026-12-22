# 问「里斯本在哪个国家」却收到 0.95，Batch Proof 帮你查错文件

## 📌 项目信息

- **项目名称**：batch-proof
- **项目地址**：https://github.com/shizhen-yi/batch-proof
- **项目简介**：在浏览器里按编号核对 OpenAI Batch 的 JSONL 文件，找到缺失、重复或类型不符的回执，追到原文件的具体行号。

## ✍️ 推荐理由

[打开两条请求的中文示例](https://shizhen-yi.github.io/shizhen-yi/batch-proof/receipts.html?case=scores&lang=zh)。不用登录，也不用传自己的文件。

第一条聊天请求问里斯本在哪个国家。按 `custom_id` 去结果文件里找，找到了编号相同、状态码为 200 的一条记录。可里面只有一个分数，0.95。

我在这组虚构样例里让两批任务都从 `row-1` 开始编号，又故意拿错了结果文件。那个分数来自另一道题，评的是“里斯本”和“葡萄牙首都”的相关性。两份文件的行数、编号都能对上。Batch Proof 读到回执里标明的 `score`，发现它和聊天请求的类型冲突，拦住了行号表导出。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [中文说明和本地运行方法](https://github.com/shizhen-yi/batch-proof/blob/main/README.zh-CN.md) |
| 演示地址 | [换一次文件，观察导出按钮](https://shizhen-yi.github.io/shizhen-yi/batch-proof/receipts.html?case=scores&lang=zh) |
| 视频介绍 | [10 秒操作实录和中文步骤](https://shizhen-yi.github.io/shizhen-yi/batch-proof/chat-or-scores.html?lang=zh) |

## 🖼️ 项目图片

![右上角显示导出受阻，右下角列出两条类型冲突的回执及其在两份文件里的行号](https://raw.githubusercontent.com/shizhen-yi/batch-proof/18c0c08cf466862ef0685d08677ffb1fe99dd102/docs/chat-or-scores.png)

## 💡 使用心得

保留结果文件，点「换成 score.jsonl」，看看第 1 条请求对应结果文件的第几行。再点「换回 chat.jsonl」。如果你试了，欢迎在[项目 Issues](https://github.com/shizhen-yi/batch-proof/issues)说说你看到的行号，还有哪条提示让你看出拿错了文件。只聊示例就好。

如果两批都是聊天任务，又复用了相同编号，这项检查就可能漏掉错配。我会再查提交时保存的任务编号和原始请求文件。

## 接入或使用示例

在仓库根目录用 Python 3.9 或更高版本分别运行以下两条命令。只用标准库。

```sh
python3 tools/reconcile.py examples/receipts/operation/chat.jsonl examples/receipts/operation/results.jsonl
```

第一条命令会报告两处 `operation_mismatch`，退出码为 1。换成评分请求再跑。

```sh
python3 tools/reconcile.py examples/receipts/operation/score.jsonl examples/receipts/operation/results.jsonl
```

这次 `matched` 为 2，退出码为 0。两组文件和评分接口均为演示构造，未调用模型。

我是 Batch Proof 的维护者 Zack Shi。自有代码采用 MIT 许可，开发、测试和文稿整理有 AI 辅助。
