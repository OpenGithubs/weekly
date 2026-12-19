# IAP Break-Even 订阅应用商业决策模型

## 📌 项目信息

- **项目名称**　iap-break-even
- **项目地址**　https://github.com/Dot1226/iap-break-even
- **项目简介**　用订阅、续订、退款和获客成本预测应用的资金缺口与回本时间。AI 应用还可测算免费用量、订阅额度和 Token 加购包的履约成本。

## ✍️ 推荐理由

作者自荐。开发者决定要不要再投一轮广告时，经常需要同时回答两个问题：新增用户贡献的钱够不够覆盖获客费，已有现金能不能撑到商店打款。

IAP Break-Even 把每月新增用户分批跟踪，将下单、服务交付和实际到账分开计算。完整模型提供 29 组可复算的例子，支持 JSON 保存和 Excel 导出。TypeScript 计算逻辑与界面分离，可以直接查看每个假设如何影响结果。项目使用 MIT 许可证，完整测算台可下载为单个 HTML 离线使用。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [情景手册](https://github.com/Dot1226/iap-break-even/blob/main/docs/SCENARIOS.md) |
| 演示地址 | [回本快算](https://dot1226.github.io/iap-break-even/payback/zh/) · [完整模型](https://dot1226.github.io/iap-break-even/) |
| 相关讨论 | [V2EX 分享创造](https://www.v2ex.com/t/1265305) |

## 🖼️ 项目图片

![完整模型的参数面板、回本里程碑与逐月现金趋势](https://raw.githubusercontent.com/Dot1226/iap-break-even/main/docs/assets/dashboard.png)

## 使用示例

打开回本快算，把默认回款延迟从 1 个月调到 2 个月。虚构示例中的 24 个月累计利润仍为 4,525 美元，现金余额却从 2,181 美元降到负 141 美元。可在逐月明细中对照净销售额与实际到账金额。快算页只模拟月付订阅，分析年付或试用时请使用完整模型。
