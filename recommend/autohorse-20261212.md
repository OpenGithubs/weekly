# 免 503 限流的 GitHub README 动态 SVG 卡片与离线开发者工具：AutoHorse

## 📌 项目信息

- **项目名称**：autohorsetoplab/autohorse
- **项目地址**：https://github.com/autohorsetoplab/autohorse
- **项目简介**：基于 Cloudflare Workers + D1 的瑞士工单风 GitHub README 动态 SVG 卡片服务（1 行替换 `github-readme-stats` 503 报错）与 9 款纯本地离线开发者小工具（MIT 协议）。
- **项目图片**：https://autohorse.top/api/card/torvalds.svg?theme=blueprint

## ✍️ 推荐理由

近期开源社区常用的 `github-readme-stats.vercel.app` 共享实例频繁触发 `503 DEPLOYMENT_PAUSED` 和 GitHub API 限流，导致大量开发者的个人主页与仓库 README 出现裂图。

AutoHorse 全部运行在 Cloudflare Workers + Static Assets + D1 SQLite 免费额度内，结合边缘缓存（`caches.default`）与 D1 快照兜底，免自建、免登录、零第三方字体依赖，提供两类高频工程能力：

1. **1 行平滑替换 `github-readme-stats`（Profile & Repo Pin 卡片）**：
   - 支持个人主页 495×195 五维雷达卡（`/api/card/USER.svg` 或 `/api/card?username=USER`）与仓库 495×148 规格铭牌卡（`/api/repo/OWNER/REPO.svg` 或 `/api/pin?username=OWNER&repo=REPO`）。
   - 提供 4 套印刷工单主题（`paper` / `dark` / `blueprint` / `terminal`），并自动兼容 `tokyonight`、`dracula`、`nord`、`matrix` 等旧主题参数。
2. **9 款纯浏览器离线小工具（Zero Upload）**：
   - 包含 XKCD 1205 自动化脚本回本计算器、GitHub 双人履历同屏 PK（`/vs/userA/userB`）、Cron 定时表达式生成器（附 GitHub Actions / Cloudflare Workers 配置）、cURL 转 `fetch()`、Linux `chmod` 权限矩阵、离线 JWT 解码与过期校验、JSON 校验与 TypeScript `interface` 推导，以及 36 款零成本开源自动化工具索引。

> 说明：我是该项目的作者，代码完全开源（MIT 协议），站点所有流量数据也在首页公开透明展示。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 演示地址 | https://autohorse.top |
| 503 迁移指南与 4 主题预览器 | https://autohorse.top/guides/github-readme-stats-alternative |
| 仓库卡片生成器 | https://autohorse.top/guides/github-repo-card-generator |
| 开源仓库 | https://github.com/autohorsetoplab/autohorse |

## 🖼️ 项目图片

![AutoHorse Blueprint Profile Card](https://autohorse.top/api/card/torvalds.svg?theme=blueprint)

![AutoHorse Dark Repo Spec Card](https://autohorse.top/api/repo/autohorsetoplab/autohorse.svg?theme=dark)

## 💡 使用心得

- **平滑迁移无痛**：如果原有 README 使用 `github-readme-stats.vercel.app/api` 或 `/api/pin`，只需替换域名为 `autohorse.top` 即可保留原有 `username`、`repo`、`theme` 参数直接出图。
- **高可用与零隐私风险**：SVG 卡片采用 1 小时边缘缓存 + D1 持久化快照，避免 GitHub API 突发限流导致裂图；所有 JWT/JSON/Cron/cURL 小工具均在浏览器本地执行，不上传敏感 Token 或配置数据。

## 接入或使用示例

在个人主页或项目 `README.md` 中直接粘贴即可使用：

```markdown
<!-- GitHub 个人主页五维雷达卡（支持 paper / dark / blueprint / terminal） -->
![GitHub Spec Card](https://autohorse.top/api/card/YOUR_USERNAME.svg?theme=blueprint)

<!-- 仓库置顶规格卡（兼容 /api/pin?username=OWNER&repo=REPO 参数） -->
![Repo Spec Card](https://autohorse.top/api/repo/OWNER/REPO.svg?theme=dark)
```
