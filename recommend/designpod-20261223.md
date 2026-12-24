# DesignPod 开源的团队 AI 设计工作室，设计资产越用越值钱

## 📌 项目信息

- **项目名称**：zhu482/designpod
- **项目地址**：https://github.com/zhu482/designpod
- **项目简介**：开源、可私有化部署的 AI 设计工作室：DESIGN.md 设计系统 + 无限画布 + 多智能体协作，设计资产形成闭环、越用越值钱。
- **项目图片**：https://assets.bezier.top/readme/v36/hero-multibot-v36-light.webp

## ✍️ 推荐理由

AI 生成设计稿很容易，难的是资产沉淀：灵感散在各处、规范只在设计师脑子里、生成结果用完就扔，团队越大越乱。

DesignPod 把这件事做成四步闭环：灵感采集（25,000+ 结构化灵感、1,000+ 整站 DESIGN.md，任意网站可反推设计规范）→ 资产管理（素材一键入库，AI 自动摘要、反推提示词，血缘图谱追踪来源）→ 资产消费（无限画布上多智能体按品牌/业务线隔离协作，产出网页、原生 pptx/pdf、海报、视频，可粘回 Figma 原生 Auto Layout）→ 资产回流（成品与规范自动回库，下次直接复用）。

团队向能力齐全：多人同屏实时画布与批注、人工审批工作流、飞书/钉钉/企微/Slack 推送、Docker 自托管 + VPC + OIDC/SSO。直连本机已订阅的 Claude Code / Codex / Cursor 等 CLI，零额外费用，也支持 BYOK 与本地模型；双向 MCP，编码智能体可直接调用。

Apache-2.0 开源，macOS 签名 DMG 与 Homebrew 一键安装，2026-12-15 开源后持续高频迭代。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 官方网站 | https://designpod.cc |
| 中文文档 | https://github.com/zhu482/designpod/blob/main/README.zh-CN.md |
| 版本下载 | https://github.com/zhu482/designpod/releases/latest |

## 🖼️ 项目图片

![DesignPod 多 BOT 协作画布](https://assets.bezier.top/readme/v36/hero-multibot-v36-light.webp)

![DesignPod 资产血缘图谱](https://assets.bezier.top/readme/v11b/hero-sub-graph-zh-light.webp)

## 接入或使用示例

```bash
brew install --cask zhu482/designpod/designpod
```

也可以用 Docker Compose 自托管，见仓库 README。
