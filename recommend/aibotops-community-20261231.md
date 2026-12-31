# AibotOps Community：用两段测试看清 AI 解读与网页 SSH 的边界

## 📌 项目信息

- **项目名称**：whatmryang/AibotOps-Community
- **项目地址**：https://github.com/whatmryang/AibotOps-Community
- **项目简介**：自托管 Linux 运维面板，集中查看最多 3 台主机的资源告警，按需请 AI 解读读数，再由管理员打开对应主机的 SSH 终端排查。
- **项目图片**：https://raw.githubusercontent.com/whatmryang/AibotOps-Community/main/docs/images/hosts.png

## ✍️ 推荐理由

给运维面板接入大模型后，我们更关心两个问题：点「解读」时到底发出了什么？从主机卡片打开终端时，又是谁在操作？

在社区版里，这两个问题可以沿着同一个测试文件读下去。

**第一段看模型请求。** [后端的解读函数](https://github.com/whatmryang/AibotOps-Community/blob/d66534d70625ef6db19e442b0b0701032f817d89/backend/main.py#L224-L237)把 CPU、内存和根分区的占用率放进提示词，要求模型给出人工检查建议。[测试第 80–84 行](https://github.com/whatmryang/AibotOps-Community/blob/d66534d70625ef6db19e442b0b0701032f817d89/test_smoke.py#L80-L84)用模拟接口接收请求，检查请求体里没有样例地址、用户名等指定字符串。它检查的是这个示例请求，不是对所有部署的数据安全承诺。

**第二段看终端。** 紧接着的[第 85–91 行](https://github.com/whatmryang/AibotOps-Community/blob/d66534d70625ef6db19e442b0b0701032f817d89/test_smoke.py#L85-L91)单独打开 WebSocket，连接临时 SSH 服务，核对提示符和输入回显，再检查连接记录。这里发出输入的是测试客户端，不是上一步的模型。实际使用时，管理员决定是否打开终端、执行什么操作。

两段测试放在一起，很适合拿来讨论一个设计选择：模型能对读数作解释，并不意味着它需要持有主机操作权限。比如根分区占用 92%，光凭这个数看不出是日志还是备份占了空间。要判断具体原因，仍需要人到对应机器上核实。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文部署说明与版本对照 | [晋元网络 · AibotOps](https://www.jyops.cn/products/aibotops.html) |
| 本地测试准备 | [社区版 README](https://github.com/whatmryang/AibotOps-Community#日常维护) |
| 英文文档 | [English setup guide](https://github.com/whatmryang/AibotOps-Community/blob/main/README.en.md) |

## 🖼️ 项目图片

![隔离测试环境的三个示例节点，备份节点磁盘占用 92%](https://raw.githubusercontent.com/whatmryang/AibotOps-Community/main/docs/images/hosts.png)

## 💡 适用范围

社区版采用 Apache-2.0 许可，限单管理员、最多 3 台 SSH 直连的 Linux 主机。可用 Docker Compose 自托管。AI 解读默认关闭，接入第三方模型可能另计费用。界面中的主机和采样数据来自隔离测试环境，不能当作真实客户案例。

晋元网络开发团队自荐，文字由 AI 辅助整理。官网另有商业版，这份推荐只介绍开源社区版。
