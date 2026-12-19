# 用 cite-or-die 查一条 AI 引用为什么被删

## 📌 项目信息

- **项目名称**：VelVet8418/cite-or-die
- **项目地址**：https://github.com/VelVet8418/cite-or-die
- **项目简介**：一个开源的 Claude Code 调研插件，给每条说法编号，把原文摘录和最终删改理由一起留在报告旁边。
- **项目图片**：https://raw.githubusercontent.com/VelVet8418/cite-or-die/main/assets/ledger.png

## ✍️ 推荐理由

链接能打开，摘录却答错了问题。仓库里有个例子，记者用一份名单的更新日期去证明两国互免签证的生效日期。核查员重看网页，在另一处表格里找到了相关信息。原来的摘录仍然缺少国家、护照类型和生效日，编辑把那一句删了。

我是这个项目的维护者。做技术选型时，类似的问题也会出现在版本说明里。比如，今天的文档写着支持某功能，能据此断定上一个版本也支持吗？

cite-or-die 把采集、核查和写稿分开。只读核查员可以重看来源，不能改记者原稿。读者拿到报告后，能沿着同一个编号比较原话、证据和编辑决定，也能查到没进入成稿的句子。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [中文说明](https://github.com/VelVet8418/cite-or-die/blob/main/README.zh-CN.md) |
| 演示地址 | [试判三条引用，无需登录](https://velvet8418.github.io/cite-or-die/) |
| 相关讨论 | [反馈第一次遇到的问题](https://github.com/VelVet8418/cite-or-die/issues/1) |

## 🖼️ 项目图片

![公开案例的核查账本节选](https://raw.githubusercontent.com/VelVet8418/cite-or-die/main/assets/ledger.png)

## 💡 使用心得

想查证据链，可以先用仓库附带的案例。想调查自己的公开问题，需要在 Claude Code 或 CodeBuddy CLI 里运行，会使用自己的模型额度。多轮核查要花时间，重要结论仍需人工回查。

## 接入或使用示例

下载源码并解压，在仓库根目录使用 Python 3.10 或更高版本运行以下命令。

```bash
python scripts/check_run.py --demo
```

命令只读取保存的记录，不调用模型。示例中共 58 条说法，保留 53 条，改写 3 条，删除 2 条。搜索 `T3-11 KILL` 就能定位上面的日期案例。

个人开源项目，作者自荐。本文由 AI 辅助撰写。
