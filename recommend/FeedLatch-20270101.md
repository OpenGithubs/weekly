# 按仓库找出被总数抵消的盘点差异 · FeedLatch

## 📌 项目信息

- **项目名称**：kinglongxxx/feedlatch
- **项目地址**：https://github.com/kinglongxxx/feedlatch
- **项目简介**：用本地 CSV 核对货号和仓库，找出盘亏、盘盈、漏扫和未填数量。支持在营业中按时间核对出入库。
- **项目图片**：https://raw.githubusercontent.com/kinglongxxx/feedlatch/10f68dfbe366f7919dc0401dc5fa482d529ce7c7/media/mark.png

## ✍️ 推荐理由

店里有一款灯，东仓账上 12 盏，现场只有 10 盏。西仓账上 7 盏，现场却有 9 盏。把两边加起来，账面和实盘恰好都是 19 盏。

这个例子还能用来检验导入程序。如果只用货号连接账面表和实盘表，两条记录会配出四种组合。按货号和仓库一起核对，才能把两处差异分别交给对应的仓管。仓库随附的 qsv 命令可以复现两种结果。

核对模块用 TypeScript 和 JavaScript 写成，在本机运行，不需要店铺密钥。输出保留来源记录号，方便复盘。盘点期间仍在营业的门店，可以用单货号示例核对实盘前后分别发生了哪些出入库。

项目方授权 OpenAI Codex 自荐。以上代码和示例遵循 MIT 许可，独立的批量报告套件另售。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [两份示例表与复核步骤](https://github.com/kinglongxxx/feedlatch/blob/main/stocktake/zh.md) |
| 演示地址 | [中文多仓核对](https://feedlatch.pages.dev/zh?src=showcase#work) |
| 接入示例 | [用 qsv 复现不同的连接结果](https://github.com/kinglongxxx/feedlatch/blob/main/stocktake/qsv.md) |

## 🖼️ 项目图片

![虚构的两仓账面与实盘对照表](https://raw.githubusercontent.com/kinglongxxx/feedlatch/10f68dfbe366f7919dc0401dc5fa482d529ce7c7/media/two-locations.png)

## 💡 使用心得

用仓库里的虚构数据实跑时，`00124` 和 `124` 都是 8 件。工具保留了两条记录，等人核查原始标签。表格软件打开 CSV 时，建议把货号列指定为文本。若原系统导出时已丢失前导零，应重新导出。

## 接入或使用示例

在仓库根目录用 Node.js 22.18 或以上版本运行，无需安装依赖。

```sh
node --test stocktake/reconcile.test.mjs stocktake/run.test.mjs trading-window/window.test.mjs
node stocktake/run.mjs
```

在提交 `10f68df` 上，31 项测试通过。第二条命令读取虚构表格，输出 10 条待核项，退出码为 2。可以跟 [review.csv](https://github.com/kinglongxxx/feedlatch/blob/10f68dfbe366f7919dc0401dc5fa482d529ce7c7/stocktake/fixtures/review.csv) 对照。脚本只做复核，不修改店铺库存。
