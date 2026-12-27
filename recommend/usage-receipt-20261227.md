# Usage Receipt · 离线复算 API 费用

## 📌 项目信息

- **项目名称**：usage-receipt
- **项目地址**：https://github.com/wlgljh/usage-receipt
- **项目简介**：在浏览器里离线复算同一批 API 用量，遇到缺失的缓存读数时，算出两份报价各自的费用范围和同价条件。

## ✍️ 推荐理由

一条回执只写了输入 4,000 个 Token，没写其中多少命中缓存。能把空白当成零，直接选便宜的那家吗？

[打开三条回执的示例](https://wlgljh.github.io/usage-receipt/#zh/missing)。第一条命中 6,000 个，第二条明确写了 0，第三条就是上面那条。按两份虚构报价，把这批用量重复 1,000 次，结果如下。

| 第三条命中数 | 整批命中数 | A 总价（美元） | B 总价（美元） | 结果 |
| ---: | ---: | ---: | ---: | :--- |
| 0 | 6,000 | 37.60 | 39.25 | A 省 1.65 美元 |
| 3,000 | 9,000 | 32.80 | 32.80 | 同价 |
| 4,000 | 10,000 | 31.20 | 30.65 | B 省 0.55 美元 |

B 的普通输入较贵，缓存读取却更便宜。只要第三条命中超过 3,000 个，B 就更划算。直接把空白当成零，可能会多花钱。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | [中文说明](https://github.com/wlgljh/usage-receipt/blob/main/README.zh.md) |
| 演示地址 | [试算缺失读数](https://wlgljh.github.io/usage-receipt/#zh/missing) · [从表格粘贴](https://wlgljh.github.io/usage-receipt/#zh/csv) |
| 离线使用 | [下载 v2.1.0 的单个 HTML 文件](https://github.com/wlgljh/usage-receipt/releases/tag/v2.1.0) |

## 💡 使用心得

页面要填的是**整批**命中数。想试第三条命中 3,000 个，就点「试算 9,000」。点「撤销试填」，再试 8,999 和 9,001，就能看到价差换了方向。试填只是假设，原始回执不会被改写。

换自己的数据时，可以下载单文件版，用浏览器打开，粘贴脱敏后的 JSON、JSONL 或表格。一次只比较同一模型、同一计费条件下的用量。示例的输入总量已包含缓存读取。若服务商把读取量另计，缺了读数就要先补齐。

## 接入或使用示例

在项目根目录用 Node.js 20 或更新版本运行，无需安装依赖。

```sh
node receipt.cjs examples/missing.jsonl examples/ttl-rates.json 1000
node receipt.cjs examples/missing.jsonl examples/ttl-rates.json 1000 --read-total=9000
```

第一条输出每个区间里哪家便宜，第二条输出两份总价和差额。此时 `differenceBminusA` 为 `"0"`。
