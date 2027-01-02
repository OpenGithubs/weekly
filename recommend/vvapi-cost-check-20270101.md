# VVAPI Cost Check：缓存写入缺价时，预算应该怎么算？

## 📌 项目信息

- **项目名称**：vvapi-cost-check
- **项目地址**：https://github.com/vvapi-labs/vvapi-cost-check
- **项目简介**：用 Node.js 在本地读取 JSON 报价，分别计算普通输入、输出、缓存读取和写入的人民币成本。

## ✍️ 推荐理由

我们是工具维护者，也运营示例报价源澄川 API。对比两条报价时，常见的错误是把未提供的缓存写入价当成免费。这个命令行工具只检查本次用到的费率。缺价时返回 null 和缺失字段，明确写成零的费率仍按零计。即使两行型号相同，也分别输出结果。费率先转成定点整数，再用 BigInt 计算。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文说明 | [参数、算例与限制](https://github.com/vvapi-labs/vvapi-cost-check/blob/main/README.zh-CN.md) |
| 演示地址 | [网页预算计算器](https://vvapi.xyz/tools/token-calculator?via=github) |

## 使用示例

在仓库根目录用 Node.js 24 运行，无需安装依赖或填写密钥。

```sh
node --test cost.test.mjs
node cost.mjs example.json 2000 500 0 0 10000
node cost.mjs example.json 0 0 250 1 1
```

第一组负载下，两行虚拟报价算出 80 元和 95 元。第二组只读 250 个缓存 Token、写 1 个 Token，第一行缺少写入价，第二行读价为零，合计 0.0000025 元。预算未计入逐笔取整、最低扣费或重试。

由 VVAPI 自荐，文字经 AI 辅助整理。
