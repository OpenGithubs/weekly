# 项目短标题:/video，在 Claude Code 里一句话做出发布视频

## 📌 项目信息

- **项目名称**：video-skill
- **项目地址**：https://github.com/munvard/video-skill
- **项目简介**：一个 Claude Code 技能（skill）。输入 `/video`，它读项目的 README、网站和截图，写分镜，做动效或 Blender 3D，用代码生成音乐和音效，渲染 9:16 和 16:9 视频，并逐帧检查后才交付。
- **项目图片**：https://raw.githubusercontent.com/munvard/video-skill/main/docs/films/media/readme/hero.webp

## ✍️ 推荐理由

想给自己的 App 做发布视频，但不会 After Effects，也不想为视频模型付钱，所以做了这个技能。

- 每一帧都会检查：开头不能是空帧，文字要够大够清楚，字幕有足够的阅读时间，响度和峰值合格。检查不通过就不交付。
- 动效用浏览器渲染，3D 用 Blender，音乐和音效由代码生成。全部在自己的电脑上运行，不需要 API key，不调用付费视频模型。
- 它会记住你对每个视频的评价，下次按你的口味做。
- README 里有同一个提示词装和不装这个技能的对比（docs/unslop），包括耗时、花费和一次失败的运行，都公开。

不足：需要 Claude Code（付费订阅或 API 账号）；一个 3D 视频要渲染几十分钟；需要 ffmpeg 和 Python。MIT 协议。

安装（在 Claude Code 里）：

```
/plugin marketplace add munvard/video-skill
/plugin install video@video-skill
```

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | https://munvard.github.io/video-skill |
| 其他仓库 | https://github.com/munvard/video-skill/tree/main/docs/unslop |

## 🖼️ 项目图片

![/video 做出的四个视频](https://raw.githubusercontent.com/munvard/video-skill/main/docs/films/media/readme/hero.webp)
