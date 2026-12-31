# 零依赖离线单文件大屏年会抽奖网页:2027-annual-lottery-web

## 📌 项目信息

- **项目名称**：2027-annual-lottery-web
- **项目地址**：https://github.com/dandelion-promise520/2027-annual-lottery-web
- **项目简介**：专为 2027 年会与团队活动打造的免安装离线单文件 HTML 大屏抽奖工具，支持 Excel 名单粘贴去重、加密随机公示、弃奖补抽、3 套舞台主题与一键导出定制离线单文件。
- **项目图片**：https://raw.githubusercontent.com/dandelion-promise520/2027-annual-lottery-web/main/docs/crimson.png

## ✍️ 推荐理由

临近年底公司年会和部门聚餐，市面上常见的抽奖软件要么弹窗广告多、要么需要注册付费或依赖酒店不稳定的网络。`2027-annual-lottery-web` 采用零外部依赖的单文件 HTML5 实现（MIT 开源），直接双击即可断网全屏投屏，亮点包括：

1. **Excel / WPS 名单直接粘贴导入**：支持「姓名」或「姓名 + 部门」，自动过滤空行与重名；
2. **真随机可现场公示**：基于浏览器 `crypto.getRandomValues()` + Fisher-Yates 洗牌算法，内置公平规则公示弹窗，无任何暗箱逻辑；
3. **支持现场弃奖补抽与 CSV 导出**：缺席中奖者可一键标记弃奖并自动补抽，中奖名单导出 UTF-8 BOM CSV 直接在 Excel 打开不乱码；
4. **一键导出定制离线单文件 HTML（v1.1.0）**：在线配好公司标题、上传 Logo、粘贴名单后，可一键打包导出独立离线 HTML 文件，带去年会现场断网双击即用，名单数据全程留在本地零上传。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | https://dandelion-promise520.github.io/2027-annual-lottery-web/ |
| 其他仓库 | https://github.com/dandelion-promise520/2026-annual-wrap-card |
| 工具聚合 | https://dandelion-promise520.github.io/ |

## 🖼️ 项目图片

![2027 年会抽奖大屏（朱砂鎏金主题）](https://raw.githubusercontent.com/dandelion-promise520/2027-annual-lottery-web/main/docs/crimson.png)

![2027 年会抽奖大屏（曜石黑金主题）](https://raw.githubusercontent.com/dandelion-promise520/2027-annual-lottery-web/main/docs/obsidian.png)
