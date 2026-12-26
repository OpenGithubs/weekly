# 一词一画点亮 7,298 词开源插画英语词库: Word Atlas（词光）

## 📌 项目信息

- **项目名称**：designfuchen/word-atlas
- **项目地址**：https://github.com/designfuchen/word-atlas
- **项目简介**：6,244+★ MIT 代码 + CC BY 4.0 开源插画英语词库（7,298 词场景插画、14,596 句英美双音完整例句、3D 词根星图与 FSRS-6 间隔重复），提供免登录网页版与纯原生离线 iOS 客户端。
- **项目图片**：https://raw.githubusercontent.com/designfuchen/word-atlas/main/docs/assets/cover-v2.jpg

## ✍️ 推荐理由

传统背单词工具大多是纯文字卡片叠加高频弹窗广告，备考雅思 / 托福 / PTE / GRE 的学习者很容易陷入机械遗忘。**Word Atlas（词光）** 把视觉双编码和现代记忆科学做成了完全开源的开放教育资源（OER）：

1. **7,298 词「一词一画」多模态数据集（CC BY 4.0 开放）**：每个学术核心词条均包含结构化 JSON/CSV（`data/word-atlas.json`）、原创场景插画、词族关联与英美双音完整例句，支持开发者与教育者自由二次开发。
2. **现代 FSRS-6 间隔重复引擎**：Web 端采用 `ts-fsrs` 5.4.2 + Vite 6 + React 19，打开浏览器即可零注册本地学习；原生 iOS 端（v1.2.6）采用纯 SwiftUI + 本地 SQLite + 120Hz Metal 单次实例化 3D 词根星图 + 逐行移植并通过 26,235 步黄金校验的 Swift FSRS-6，100% 离线零广告。
3. **社区活跃度高**：仓库已获 **6,244+ Stars / 1,307+ Forks**，已入选 `yvoronoy/awesome-english`（5.1k★）、`ucatal/awesome-ielts`（1.1k★）与 `StudentSuite/awesome-study-resources` 等精选开源清单。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://api.billswise.cn/app/ |
| 官方指南 | https://api.billswise.cn/app/en/guides/ |
| 演示地址 | https://0xlei.tech/words/ |
| iOS 原生客户端 | https://apps.apple.com/app/id6827459612 |
| 圣诞 3 天 Pro 体验码 | https://apps.apple.com/redeem?ctx=offercodes&id=6827459612&code=WORDATLAS3 |
| 媒体资料包 | https://api.billswise.cn/app/press/ |

## 🖼️ 项目图片

![Word Atlas 词光插画词图封面](https://raw.githubusercontent.com/designfuchen/word-atlas/main/docs/assets/cover-v2.jpg)

## 💡 使用心得

- **零门槛即开即学**：网页版 `https://0xlei.tech/words/` 无需账号、不收集个人隐私，进度保存在本地浏览器，适合电脑端刷词与查词族。
- **通勤与飞行离线复习**：iOS 原生版支持简/繁/英/日/韩 5 套界面，提供每日免费新词额度与《小王子》全本免费读，考期调度器会自动限制每日新词上限并预留考前 7 天巩固复习，避免复习雪崩；圣诞期间可通过官方代码 `WORDATLAS3` 免费体验 3 天完整 Pro。

## 接入或使用示例

```bash
git clone https://github.com/designfuchen/word-atlas.git
cd word-atlas
npm install
npm run dev
```

也可以直接下载 `data/word-atlas.json` 或 `data/word-atlas.csv`（CC BY 4.0）用于词表分析或自建 Anki 卡片。
