# AI 绘画与电影级视频制作提示词工具箱：Image Prompts

## 📌 项目信息

- **项目名称**：LingyiChen-AI/image-prompts
- **项目地址**：https://github.com/LingyiChen-AI/image-prompts
- **项目简介**：面向 Midjourney、FLUX、Stable Diffusion、Seedance 2.0 / 即梦的开源提示词系统，支持图生词、文扩词及一句话生成完整影视制作全案 Skill。

## ✍️ 推荐理由

用 AI 生成高质量画面和连续分镜视频时，普通描述词往往缺乏摄影机位、光线层次、美术风格与镜头衔接信息。Image Prompts 将一套经过实战打磨的视觉提示词工程拆成三个即插即用的模块：`Image to Prompt` 上传参考图即可反推出结构化 JSON 与百词内精准还原提示词；`Text to Prompt` 按 7 步公式把一句灵感扩写成细节饱满的专业生图词；`cinematic-prompt` 则是一个 Claude Code Skill，只需输入一句话主题，就能自动输出角色设定、场景、剧本、分镜表、逐镜头视频提示词以及声音设计。

为了保证专业度同时控制提示词体积，仓库内置了 300+ 电影风格、500+ 分镜画面词库与 300 条脚本分镜模板，AI 会按场景需求按需查阅。适用于 Midjourney、Stable Diffusion、FLUX 以及 Seedance 2.0 / 即梦等主流生图与视频模型。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目介绍页 | https://lingyichen-ai.github.io/image-prompts/ |
| 仓库源码 | https://github.com/LingyiChen-AI/image-prompts |

## 💡 使用心得

- **前两个模块零代码门槛**：不装任何工具也能用，直接把 `image-to-prompt.md` 或 `text-to-prompt.md` 粘贴为任意大模型的 System Prompt 即可反推或扩写提示词。
- **做 AI 短片强烈推荐 `cinematic-prompt` Skill**：在 Claude Code 里输入「帮我生成一个武松打虎的完整剧本和分镜提示词」，能直接拿到结构化的镜头表与视频模型可用的分镜词，配合 Seedance 2.0 / 即梦出片效率极高。

## 接入或使用示例

```bash
# 克隆仓库并将电影级制作全案 Skill 安装到 Claude Code
git clone https://github.com/LingyiChen-AI/image-prompts.git
cp -r image-prompts/skills/cinematic-prompt ~/.claude/skills/cinematic-prompt
```

重启 Claude Code 后直接输入主题即可生成全套脚本与分镜提示词，例如：

```text
帮我生成一个赛博朋克雨夜追逐短片的完整剧本、分镜表与视频提示词
```
