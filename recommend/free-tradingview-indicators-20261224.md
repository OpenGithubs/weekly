# 项目短标题:TradingView 开源指标合集 free-tradingview-indicators

## 📌 项目信息

- **项目名称**：FibAlgo/free-tradingview-indicators
- **项目地址**：https://github.com/FibAlgo/free-tradingview-indicators
- **项目简介**：8 个 TradingView 开源指标和 1 个 Pine 函数库，涵盖 ICT、威科夫、斐波那契和仓位计算，全部用 Pine Script v6 编写。
- **项目图片**：https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp

## ✍️ 推荐理由

我们是项目作者，这是自荐。ICT、威科夫这类画法，很多教程只讲图上怎么看。这个仓库把它们写成了明确的条件，每个指标一个 `.pine` 文件，可以直接看代码是怎么判断的，也可以改成自己的版本。

比较值得看的三个：

- **Event Stats（事件统计）**：选一个事件，例如 RSI 上穿 30，它会统计这个事件在当前图表上出现过多少次、之后价格怎么走，并与全部 K 线的基准对比。
- **Wyckoff Nine Tests（威科夫九项测试）**：把威科夫的九项买入测试和九项卖出测试逐项写成条件，在图表上评分。
- **Risk & Reward Guardrail（仓位与风险计算）**：按账户规模、单笔风险和止损距离计算仓位，并画出 1R、2R、3R 的价位。

采用 MPL-2.0 许可证，有简体中文 README，指标界面是英文。这些指标只做测算、统计和标注，不预测走势，不构成投资建议。我们另有收费指标，不在这个仓库里。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/FibAlgo/free-tradingview-indicators/blob/main/README.zh-CN.md |
| 其他仓库 | https://github.com/FibAlgo/technical-analysis-vs-coin-flip |

## 🖼️ 项目图片

![Wyckoff Nine Tests：九项买入与卖出测试的表格，K 线上标出抛售高潮](https://fibalgo.com/images/showcase/v2/wyckoff-nine-tests-card-960.webp)

##  接入或使用示例

1. 打开 `indicators` 目录里的 `.pine` 文件，复制到 TradingView 的 Pine 编辑器，点击“添加到图表”。
2. 或者点开 README 里的 TradingView 链接，直接把指标加到图表上。

不需要注册我们的网站。
