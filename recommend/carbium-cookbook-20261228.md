# 同一个 Solana 任务，用四种语言各写一遍：Carbium cookbook

## 📌 项目信息

- **项目名称**：cookbook（维护者自荐）
- **项目地址**：https://github.com/carbium-sh/cookbook
- **项目简介**：用 TypeScript、Python、Rust、Go 编写的 Solana 小示例，每个示例只做一件事。

## ✍️ 推荐理由

我们是 Carbium，这个仓库由我们维护。

刚接触 Solana 接口时，文档里的例子常常只有一种语言。这个仓库把同一个任务用四种语言各写一遍，放在同一个目录下，可以对照着读，也可以把其中一个短文件直接复制到自己的代码里。

目前有十个任务，包括：

- 读取钱包的 SOL 余额
- 查询一笔交易的状态和内容
- 翻页读取钱包的历史签名
- 列出钱包持有的代币和 NFT
- 通过 WebSocket 接收一个钱包的交易通知
- 离线验证 Webhook 签名

每个示例只输出一行 JSON。接口拒绝请求时，HTTP 状态码、错误码和说明会写到 stderr，退出码为 1，方便放进脚本里判断。示例不保存私钥，也不签名或发送交易。

需要说明的是，示例调用的是 Carbium 的接口，服务端代码不开源。报价、构建未签名的兑换交易、读取价格这三个示例不需要密钥，每个 IP 每分钟最多 30 次。其他调用接口的示例要先在 carbium.sh 申请免费密钥。文档目前只有英文，仓库采用 MIT 许可。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [API 文档（英文）](https://carbium.sh/docs) |
| 示例目录 | [全部十个任务](https://github.com/carbium-sh/cookbook#recipes) |
| 其他仓库 | [SDK 和工具列表](https://carbium.sh/sdk) |

## 💡 使用心得

想先看效果，可以从「报价」开始，它不需要密钥。返回的数量都是最小单位的整数字符串，例如 USDC 有 6 位小数，`592869` 就是 0.592869 USDC。

## 接入或使用示例

需要 Node.js 24：

```bash
git clone https://github.com/carbium-sh/cookbook
cd cookbook/quote/quote-a-swap/typescript
npm install
node main.ts
```

程序查询 0.01 SOL 可以换成多少 USDC。2026 年 12 月 28 日运行时，输出中的 `outAmount` 是 `592869`。
