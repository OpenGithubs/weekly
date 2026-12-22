# 出国前查手机能不能用 eSIM、算这趟要多少流量：esim-travel-tools

## 📌 项目信息

- **项目名称**：feivora/esim-travel-tools
- **项目地址**：https://github.com/feivora/esim-travel-tools
- **项目简介**：零依赖的 JavaScript 库和命令行，回答出国前的两个问题：手机能不能装旅行 eSIM、这趟行程大概要多少流量；同一套逻辑还做成了浏览器插件和 Telegram 机器人。

## ✍️ 推荐理由

我们是项目作者，Feivora eSIM 团队（巴塞罗那的旅行 eSIM 小店，网站本身也卖 eSIM）。

同一款手机，在不同地方买的版本能不能用 eSIM 可能不一样：比如国行 iPhone 15 Pro 是双实体卡、没有 eSIM，欧洲版却有。网上不少回答凭印象给结论，我们把判断规则整理成数据表，每条都带苹果、三星、谷歌官方支持页的网址和核对日期；官方没列出的机型返回 `check`，提示用户拨 `*#06#` 看有没有 EID，或在设置里找「添加 eSIM」，不替用户猜。

流量估算按每天用地图、刷网页、社交、视频、通话的小时数，乘上运营商公开的每小时平均用量，再加 20% 余量，系数同样带出处（Netflix 帮助中心、StarHub、Lowi、One NZ、Vodafone UK）。

代码零依赖，Node 18 以上直接运行，自带 `node --test` 测试。仓库里另有一个浏览器插件（Firefox / Chrome / Edge 共用一份代码）和一个跑在 Cloudflare Workers 免费档上的 Telegram 机器人，三处共用这套逻辑，都不收集、不上传任何数据。MIT 协议。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 演示地址 | [手机 eSIM 检测（网页版，免登录）](https://esim.feivora.com/guide/phone-esim-check/?ref=opengithubs) |
| 演示地址 | [旅行流量计算器（网页版，免登录）](https://esim.feivora.com/tools/data-usage/?ref=opengithubs) |
| 使用文档 | [库和命令行说明](https://github.com/feivora/esim-travel-tools/blob/main/esim-travel-tools/README.md) |

## 接入或使用示例

需要 Node.js 18 以上，不用装依赖：

```sh
git clone https://github.com/feivora/esim-travel-tools.git
cd esim-travel-tools/esim-travel-tools
node cli.js iphone 15pro cn   # 国行 iPhone 15 Pro：verdict "no"
node cli.js data 10 medium    # About 8.2 GB for 10 days (699 MB/day, +20% margin)
```

在代码里调用：

```js
import { iphone, tripData } from "./index.js";

iphone({ modelId: "15pro", region: "eu" }); // { verdict: "yes", ... }
tripData({ days: 10, preset: "medium" });   // { needGb: 8.2, mbPerDay: 699, ... }
```
