# 一句话生成可导入 ComfyUI 工作流：ComfyUI Workflow Skill

## 📌 项目信息

- **项目名称**：LingyiChen-AI/comfyui-workflow-skill
- **项目地址**：https://github.com/LingyiChen-AI/comfyui-workflow-skill
- **项目简介**：面向 Claude Code 的 Agent Skill，通过自然语言直接生成可导入运行的 ComfyUI 工作流 JSON，内置 34 套模板与 360+ 源码级节点定义。
- **项目图片**：https://lingyichen-ai.github.io/comfyui-workflow-skill/img/01.webp

## ✍️ 推荐理由

ComfyUI 节点生态极为丰富，但手动画线搭建多模型串联工作流门槛高、字段类型容易填错。ComfyUI Workflow Skill 让 AI 编程助手（如 Claude Code）直接理解并输出规范的 ComfyUI 工作流 JSON：它内置 34 个覆盖 SD 1.5、SDXL、SD3、FLUX、Wan 2.2、HunyuanVideo、LTXV 等主流任务的模板，以及 360+ 个直接从 ComfyUI 源码提取的节点定义，避免了大模型“幻觉编造节点字段”的问题。

为了节省上下文 token，节点注册表被拆分为 42 个分类参考文件按需加载；生成的工作流还自带原生 `models` 字段，拖入 ComfyUI 后会自动检测缺失权重并弹窗提示下载。此外还支持结合 `comfyui_LLM_party` 在工作流内部接入 OpenAI、Claude、Gemini、Ollama、DeepSeek 等大模型节点，项目已获得 460+ Stars。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目介绍页 | https://lingyichen-ai.github.io/comfyui-workflow-skill/ |
| Linux.do 讨论帖 | https://linux.do/t/topic/1896794 |
| 可选 LLM 节点扩展 | https://github.com/heshengtao/comfyui_LLM_party |

## 🖼️ 项目图片

![生成的工作流导入 ComfyUI 后运行](https://lingyichen-ai.github.io/comfyui-workflow-skill/img/01.webp)

![用自然语言生成 FLUX 生图 + Wan2.2 图生视频工作流](https://lingyichen-ai.github.io/comfyui-workflow-skill/img/02.webp)

![多个工作流合并与更新](https://lingyichen-ai.github.io/comfyui-workflow-skill/img/03.webp)

## 💡 使用心得

- **不只适合从零生成，也适合合并改造现有工作流**：把已有 JSON 路径丢给 Claude Code，直接说「把 FLUX 生图和 Wan 2.2 图生视频拼成一条工作流」，就能自动接好中间节点与连线。
- **导入后留意缺失模型提示**：利用内置的 `models` 字段，新手不用再四处对照帖子找下载链接，直接在 ComfyUI 弹窗里补齐即可。

## 接入或使用示例

```bash
# 将仓库克隆到 Claude Code 的 skills 目录
git clone https://github.com/LingyiChen-AI/comfyui-workflow-skill.git ~/.claude/skills/comfyui-workflow
```

安装完成后重启 Claude Code，直接用自然语言提出需求即可，例如：

```text
帮我生成一个 FLUX 文生图 + Wan 2.2 图生视频的 ComfyUI 工作流
```

把生成的 `.json` 文件拖入 ComfyUI 界面，点击 Queue 即可运行。
