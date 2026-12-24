# 项目短标题:用抛硬币检验技术指标 technical-analysis-vs-coin-flip

## 📌 项目信息

- **项目名称**：FibAlgo/technical-analysis-vs-coin-flip
- **项目地址**：https://github.com/FibAlgo/technical-analysis-vs-coin-flip
- **项目简介**：用 1974 年以来的汇率，检验 RSI、MACD、K 线形态和小型 AI 模型判断方向是否比抛硬币更准，也可以换成你自己的规则。
- **项目图片**：https://raw.githubusercontent.com/FibAlgo/technical-analysis-vs-coin-flip/main/charts/overview.zh.svg

## ✍️ 推荐理由

我们是项目作者，这是自荐。很多回测只给出一个准确率，却不说明纯靠运气能得到多少。这个项目把两个数字放在一起：先统计一条规则在美联储公布的每日汇率上对了多少次，再在 200 到 2,000 个只由运气决定的市场里重新统计一遍。如果真实结果落在运气能达到的范围之内，就无法排除只是运气。

仓库里有七项研究。总览图中的九种方向判断，没有一种能排除只是运气。最直观的例子是一个小型 AI 模型：在见过的数据上准确率是 66.5%，在没见过的数据上只有 50.3%；而在完全由抛硬币生成的市场里，它在见过的数据上照样能到 66.5%。

全部是 Python 脚本，不用安装其他库，结果都可以自己重新跑一遍。采用 MIT 许可证，有简体中文 README。我们也做收费的 TradingView 指标，但不在这个仓库里。内容仅供学习，不构成投资建议。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/FibAlgo/technical-analysis-vs-coin-flip/blob/main/README.zh-CN.md |
| 其他仓库 | https://github.com/FibAlgo/free-tradingview-indicators |

## 🖼️ 项目图片

![九种方向判断的准确率，以及抛硬币市场的范围](https://raw.githubusercontent.com/FibAlgo/technical-analysis-vs-coin-flip/main/charts/overview.zh.svg)

## 💡 使用心得

适合想检验自己交易规则的人：改写 `your_rule.py` 里的 `rule()` 函数就行，如果规则用到了信号之后的数据（未来函数），脚本会提醒。要注意，数据每天只有一个汇率，没有最高价和最低价；`your_rule.py` 只统计方向对错，不计算交易成本。

##  接入或使用示例

```bash
git clone https://github.com/FibAlgo/technical-analysis-vs-coin-flip
cd technical-analysis-vs-coin-flip
python your_rule.py
```

需要 Python 3.8 或更高版本，几分钟内跑完。不改动直接运行，检验的是 RSI 规则：2,937 次信号，20 个交易日后有 48.6% 判断正确，而 95% 的抛硬币市场在 47.0% 到 53.2% 之间。
