# 一键部署在 Cloudflare 上的私人流媒体音乐站：FlareTune

## 📌 项目信息

- **项目名称**：arctan303/FlareTune
- **项目地址**：https://github.com/arctan303/FlareTune
- **项目简介**：基于 Cloudflare Workers + D1 + R2 的开源私人流媒体音乐站，支持 Web 曲库管理与原生 Android 客户端听歌，一键部署、零 VPS 运维。
- **项目图片**：https://raw.githubusercontent.com/arctan303/FlareTune/main/guide/images/readme-web-player-zh.jpg

## ✍️ 推荐理由

传统自建音乐服务器（如 Navidrome、Jellyfin）通常需要租用 VPS、维护 Docker 容器、配置反向代理与证书，还会受限于主机带宽与磁盘成本。FlareTune 换了一种思路，直接构建在 Cloudflare 边缘网络之上：Workers 承载服务端与 Web 播放器，D1 管理曲库索引与播放记录，私有 R2 存放音频与封面（免费额度含 10 GB 且免流出流量费），并针对 Cloudflare 免费额度深度优化了读取路径。

在听歌体验上，FlareTune 并不止步于网页端，而是提供了完整的双端生态：Web 端专注曲库管理、多源歌词检索、时间轴微调与 AI 辅助双语翻译；官方开源的 Jetpack Compose Android 客户端（FlareTune-Client）则专注深度听歌、后台播控与断网续播，支持手机与平板，并可与 Web 端无缝接力播放队列。同时，管理员可将私有 R2 曲库与按需开启的外部音源混排进同一张歌单，支持多成员数据隔离与 Subsonic 第三方客户端接入。对于想低成本拥有个人或家庭音乐库、又注重歌词与移动端体验的开发者和音乐爱好者，这是一个开箱即用的开源方案。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 官方网站 | https://flaretune.arcinks.com/ |
| 在线文档 | https://flaretune.arcinks.com/docs/ |
| 快速部署 | https://flaretune.arcinks.com/docs/deployment/ |
| Android 客户端 | https://github.com/arctan303/FlareTune-Client |
| 最新发行版 | https://github.com/arctan303/FlareTune/releases |
| 问题反馈 | https://github.com/arctan303/FlareTune/issues |

## 🖼️ 项目预览

![FlareTune Web 全屏播放与逐字歌词](https://raw.githubusercontent.com/arctan303/FlareTune/main/guide/images/readme-web-player-zh.jpg)

![FlareTune Web 曲库主页](https://raw.githubusercontent.com/arctan303/FlareTune/main/guide/images/readme-web-home-zh.jpg)

<p align="center">
  <img src="https://raw.githubusercontent.com/arctan303/FlareTune-Client/main/assets/preview-phone-player-zh.jpg" alt="Android 沉浸播放界面" width="260">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/arctan303/FlareTune-Client/main/assets/preview-phone-lyrics-zh.jpg" alt="Android 逐字歌词与翻译" width="260">
</p>

## 💡 快速部署与使用

1. **一键部署服务端**：确保 Cloudflare 账号已开通 R2，点击主仓库 README 中的「Deploy to Cloudflare」按钮，部署时设置至少 32 位的随机 `SETUP_SECRET`，Cloudflare 会自动创建并绑定 Worker、D1 数据库与私有 R2 存储桶。
2. **初始化管理员**：访问生成的站点地址（支持直接使用 `*.workers.dev` 或绑定自定义域名），验证密钥并创建第一位管理员账号。
3. **导入音乐与多端听歌**：在 Web 端「设置 → 站点管理 → 曲库管理」上传自有音频，或在「服务与来源 → 曲库来源」按需启用外部音源；随后前往 [FlareTune-Client Releases](https://github.com/arctan303/FlareTune-Client/releases) 下载官方 Android APK，输入实例地址登录即可开始听歌并体验跨端队列接力。
