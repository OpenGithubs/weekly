# 企业级全栈模块化后端：Mugsun Boot

## 📌 项目信息

- 项目名称：mugsun/mugsun-boot
- 项目地址：https://github.com/mugsun/mugsun-boot
- 项目简介：基于 JDK 21 和 Spring Boot 4 的 MIT 开源模块化后端，配套 Vue 3 管理后台、多库方言和可裁剪的埋点、GIS、AI 模块。
- 项目图片：https://mugsun.com/readme/start-wizard.png

## ✍️ 推荐理由

做企业后台项目时，每次开新仓基本都要重复处理几件事，比如租户隔离、按钮权限、国密审计，或者客户临近验收才提出要切达梦、金仓这类数据库。Mugsun Boot 把这些高频底座收进一个 Spring Boot 4 单体里，同时把埋点分析（含会话回放）、GIS 地图和 AI 知识库做成可裁剪模块。用不到的项目在打包期通过 Maven Profile 直接剔掉，运行期也能靠环境变量关掉，不用背着多余依赖。

为了确认性能表现靠得住，项目没有拿空表做演示，而是按 70% 头部租户倾斜灌了 1,007 万行数据，全程开启严格 ACID 落盘，把 PostgreSQL 16、MySQL 8.4、openGauss 6.0、达梦 DM8 和金仓 V9 全部 103 个页面压了一轮。PG 16 在千万级下的 P50 延迟在 19.99 ms，十万行日志用游标流式导出耗时 1.69 秒，堆内存没涨。详细结果都在官网压测页，可以按库和页面自己筛着看。

全系代码用 MIT 协议开源，没有加密包也没设付费门槛。配套的管理后台 mugsun-pc、项目生成器 start.mugsun.com 和中英双语文档也已经齐了，想先看效果可以直接开在线只读演示站。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线文档 | https://mugsun.com/boot/ |
| 在线演示 | https://demo.mugsun.com |
| 在线生成器 | https://start.mugsun.com |
| 压测明细 | https://mugsun.com/guide/benchmark |
| 配套前端 | https://github.com/mugsun/mugsun-pc |
| 国内镜像 | https://gitee.com/mugsun/mugsun-boot |

## 🖼️ 项目图片

![Mugsun 在线项目生成器](https://mugsun.com/readme/start-wizard.png)

![GIS 地图工作台](https://mugsun.com/readme/gis-map.png)

## 💡 使用心得

只想先看看页面和流程的话，直接访问只读演示站 demo.mugsun.com（账号 demo，密码 MugsunDemo2026!）就行。要开新项目，推荐先在 start.mugsun.com 勾好需要的模块和数据库方言，预览完目录树再下载压缩包，能省掉不少初期删改工作。另外项目默认不写死弱口令，Compose 首次启动会自动生成随机口令，按下面的命令打印出来登录即可。

## 接入或使用示例

只要本机装了 Docker（Compose v2.17+），克隆仓库后跑一条 `docker compose -f docker-compose.full.yml up -d --build` 就能把数据库、Redis、后端和管理后台全套拉起来，再用 `docker compose -f docker-compose.full.yml run --rm init show` 打印随机生成的管理员口令。

启动完成后浏览器打开 `http://127.0.0.1:8088`，用 `admin` 和打印出来的口令即可登录。如果只想本地改着玩或者需要按公司包名重命名，也可以直接用仓库里附带的零依赖脚本或在线生成器 start.mugsun.com 导出新工程。
