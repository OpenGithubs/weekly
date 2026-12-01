# 从剧本到动画视频的 AI 漫剧工作台：AI Comic Builder

## 📌 项目信息

- **项目名称**：LingyiChen-AI/AIComicBuilder
- **项目地址**：https://github.com/LingyiChen-AI/AIComicBuilder
- **项目简介**：开源的端到端 AI 漫剧与短片生成平台，自动完成剧本解析、角色四视图、智能分镜、首尾帧生图、视频插值与字幕合成成片。
- **项目图片**：https://lingyichen-ai.github.io/aicomicbuilder/img/01.webp

## ✍️ 推荐理由

用 AI 制作连续剧情漫剧时，最大的痛点在于角色跨镜头长相漂移、分镜难以管理以及多模型切换繁琐。AI Comic Builder 把漫剧生产拆解为清晰可控的流水线：上传 TXT / DOCX / PDF 剧本后，自动分集并提取角色，为每个角色生成正面、四分之三、侧面、背面四视图作为一致性参考；随后生成带构图、灯光与运镜指令的专业分镜（支持列表、看板视图与版本对比），逐镜头产出首尾帧、视频提示词与动画片段，最终经 FFmpeg 合成带字幕的完整成片。

每个阶段都支持单独重生成或批量触发，创作者可以随时介入微调而不必推倒重来。项目采用 Apache-2.0 协议开源（近 2,000 Stars），基于 Next.js 16 + React 19 + SQLite + FFmpeg 构建，已支持 OpenAI、Gemini、Kling、Seedance 2.0、Veo 等多家图像与视频模型，并可按项目灵活切换 16:9、9:16、1:1 等画幅比例。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线演示 | https://comic.cturing.cn/en |
| 项目介绍页 | https://lingyichen-ai.github.io/aicomicbuilder/ |
| 系统介绍视频（B 站） | https://www.bilibili.com/video/BV1gMQSBQEoi/ |
| Seedance 2.0 成片示例 | https://www.bilibili.com/video/BV1g5SDBSECs/ |
| AI 开发全过程记录 | https://github.com/LingyiChen-AI/vibe-coding |

## 🖼️ 项目图片

![分镜详情：首尾帧、视频提示词与视频片段](https://lingyichen-ai.github.io/aicomicbuilder/img/01.webp)

![剧本导入与角色自动解析](https://lingyichen-ai.github.io/aicomicbuilder/img/03.webp)

![分镜看板：按生成进度自动分列](https://lingyichen-ai.github.io/aicomicbuilder/img/05.webp)

![预览与视频合成](https://lingyichen-ai.github.io/aicomicbuilder/img/06.webp)

## 💡 使用心得

- **先锁角色四视图再批量出分镜**：把主角与主要配角的四视图确认好之后，后续镜头的角色服装与五官一致性会稳定很多。
- **善用看板视图推进长剧本**：几十个镜头并行生成时，通过看板按进度状态分列可以快速定位失败或需重绘的镜头，单独重试不影响其他片段。
- **素材与成片均可打包导出**：方便导入剪映或 Premiere 做二次配音与精剪。

## 接入或使用示例

```bash
docker run -d \
  --name ai-comic-builder \
  -p 3000:3000 \
  -v ./data:/app/data \
  -v ./uploads:/app/uploads \
  --platform linux/amd64 \
  twwch/aicomicbuilder:latest
```

启动后打开 `http://localhost:3000`，在设置页配置文本、生图与视频模型供应商（如 OpenAI / Gemini / Kling / Seedance / Veo）即可开始创作。
