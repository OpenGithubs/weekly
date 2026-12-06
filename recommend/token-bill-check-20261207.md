# 项目短标题:token-bill-check，离线核对一笔模型调用的四项费用

## 📌 项目信息

- **项目名称**：token-bill-check
- **项目地址**：https://github.com/m8500321/token-bill-check
- **项目简介**：单文件离线计算器，按普通输入、输出、缓存读取和缓存写入核对费用，比较计算金额与同一请求的账单实扣。MIT 许可。

## ✍️ 推荐理由

模型平时只看总用量，一笔请求多收或少收时，很难定位是缓存分类、费率还是分项取整口径的问题。这个工具只需四项 Token 数和四项单价，用整数 micro-USD 逐项向上取整，页面直接显示每项、合计和差额。文件可离线打开，读者可以拿自己的一笔明细复算。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文用法与算例 | https://github.com/m8500321/token-bill-check/blob/81ceaa35e97fa1d80cf91442ae7b43cb4f2f0883/README.md |
| 可下载离线版 | https://github.com/m8500321/token-bill-check/releases/download/v0.1.0/token-bill-check.html |
| 三种接口的 Token 口径练习 | https://claudeu.com/tools/usage-normalizer/ |

## 💡 使用心得

本条为 CChello contributors 维护方自荐，AI 协助整理。用离线 Chrome 复算了一组边界：四类各 1 Token，每百万单价设为 0.25、0.75、0.10、0.40 美元。四项分别向上取整得 4 micro-USD，先合计再取整则是 2 micro-USD。输入实扣 0.000002 美元时，页面显示实扣比逐项核算低 0.000002 美元。这组费率是合成样例。复核真实账单时，要按该请求实际费率和服务商的取整规则处理。
