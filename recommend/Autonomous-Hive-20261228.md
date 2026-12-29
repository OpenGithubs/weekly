# Autonomous Hive · 多个 AI 同时复核，最后回来的一票怎么算？

## 📌 项目信息

- **项目名称**：Autonomous-Hive
- **项目地址**：https://github.com/Zhou-Jia1/Autonomous-Hive
- **项目简介**：可在本机运行的多智能体工作台。点开蜂房能看到工蜂分工和工具操作，完成后可以追到报告引用的证据。
- **项目图片**：https://raw.githubusercontent.com/Zhou-Jia1/Autonomous-Hive/2362a029b3eda688feb600d60eb08c058ec6b201/docs/images/alveary.png

## ✍️ 推荐理由

作者自荐。项目里有个适合拿来讲并发的例子。两只工蜂同时检查一份方案，第一只先找出了足以推翻方案的问题。第二只工蜂晚了一步，给出的却是赞成票。该把这次调用计为失败、成功，还是直接忽略？

蜂巢把“有没有实际消耗”和“意见还能不能计票”分开处理。下面三种情况都能在[同一组测试](https://github.com/Zhou-Jia1/Autonomous-Hive/blob/2362a029b3eda688feb600d60eb08c058ec6b201/tests/test_swarm_publication.py#L405)里找到。

| 评审何时结束 | 怎么处理 |
| --- | --- |
| 请求尚未发给模型，方案已经被驳回 | 释放工蜂，不发出这次请求 |
| 请求已经发出，返回时方案已经被驳回 | 保留用量，过期的意见不计票，也不罚工蜂 |
| 成果已封存，随后又有意见返回 | 只记录调用，交付内容和学习权重保持不变 |

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 运行原理 | [工蜂怎样选任务、收集证据、复核和交付](https://github.com/Zhou-Jia1/Autonomous-Hive/blob/v0.1.0/docs/runtime.md) |
| 本机演练 | [从一次观星活动策划练习开始](https://github.com/Zhou-Jia1/Autonomous-Hive/blob/v0.1.0/docs/rehearsal.md) |
| 下载 | [v0.1.0 源码和含界面版](https://github.com/Zhou-Jia1/Autonomous-Hive/releases/tag/v0.1.0) |

## 🖼️ 项目图片

![本机演练中的三维蜂巢控制台](https://raw.githubusercontent.com/Zhou-Jia1/Autonomous-Hive/2362a029b3eda688feb600d60eb08c058ec6b201/docs/images/alveary.png)

## 💡 使用心得

先看右侧的目标进度，再点左侧的验证蜂。第一次候选被驳回时，整个任务仍能继续。等修订稿完成后，可以在报告中心打开交付物，核对它属于哪个目标、引用了哪些工具回执。

## 接入或使用示例

准备 Python 3.11 或更新版本。下载 `Hive-with-ui.zip`，解压后进入 `Hive`，运行 `python scripts/start.py`。Windows 也可以双击 `Start-Hive.cmd`。

随包演练由脚本给出模型回答，用于稳定复现初稿缺少风险说明的情况。工蜂调度、文件写入和评审实际在本机运行。这个练习不需要付费密钥，处理实际工作需要自行配置模型和适用的工具权限。
