# 项目短标题:PaymentIntegrity 在有限工时内安排理赔复核

## 📌 项目信息

- **项目名称**：payment-integrity
- **项目地址**：https://github.com/shengtenghou4-star/payment-integrity
- **项目简介**：用 ClaimForge 的评分和每笔理赔的预计工时，在浏览器里比较风险优先和预计净值优先的复核清单。

## ✍️ 推荐理由

我是项目作者。做这个工具时，我想弄清楚一个排班问题。风险最高的一笔如果要花三小时，今天先查它，其他几笔还有时间查吗？

用内置的 12 条合成记录，把复核名额设为 4，工时设为 4 小时。风险优先选出 CF-01 和 CF-02。另一种方案保留 CF-02，把 CF-01 的三个小时分给 CF-04、CF-07、CF-12。

| 工时 | 风险优先的模型估值 | 工时与名额约束下的模型估值 | 差额 |
|---|---:|---:|---:|
| 4 小时 | 7,970.82 | 8,672.36 | 701.54 |

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 在线文档 | [评分文件和计算方法](https://github.com/shengtenghou4-star/payment-integrity/blob/main/CLAIMFORGE.md) |
| 演示地址 | [浏览器试算](https://shengtenghou4-star.github.io/payment-integrity/) |
| 其他仓库 | [ClaimForge](https://github.com/shengtenghou4-star/ClaimForge) |

## 💡 使用心得

再把工时调到 6 小时，保留 4 个名额。两种方法选中相同的四笔，估值差额回到零。这个对照有助于区分工时和名额各自造成的影响。样例工时为演示假设，净值是模型估算，不能当作真实追回金额。

## 接入或使用示例

直接打开演示，或从 ClaimForge 导出评分 CSV 后在本机导入。按需补充 review_hours 列，可使用四分之一小时的倍数。文案及示例复核使用了 Codex 辅助。
