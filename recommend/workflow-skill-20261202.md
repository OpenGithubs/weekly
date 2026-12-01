# 一句话生成 Coze / Dify / ComfyUI 工作流：Workflow Skill

## 📌 项目信息

- **项目名称**：LingyiChen-AI/workflow-skill
- **项目地址**：https://github.com/LingyiChen-AI/workflow-skill
- **项目简介**：打包 coze-workflow、dify-workflow、comfyui-workflow 三个 Claude Code Skill，一句话描述即可生成三大平台可直接导入的工作流文件。
- **项目图片**：https://lingyichen-ai.github.io/workflow-skill/img/01.webp

## ✍️ 推荐理由

Coze（扣子）、Dify 与 ComfyUI 是目前最常用的三类可视化 AI 工作流平台，但各自导入格式差异巨大，手动在网页画布上逐个拖节点、连线、配置变量非常耗时。Workflow Skill 将三者整合进同一套 Claude Code Skill 集合：只需用自然语言描述业务逻辑，就能直接生成符合平台规范、包含完整节点配置、连线与自动布局的可导入文件。

项目在格式兼容性上下了很深的工程功夫：Coze 的 `.zip` 导入包经过 16 轮字节级逆向实验验证（兼容 Go `archive/zip`），覆盖 LLM、循环、插件、条件、意图识别、知识库等节点；Dify 输出的 `.dify.yml` / `.dify.json` 对照 `dify-api 1.13.3` 源码严格校验；ComfyUI 则内置 34 套模板与 360+ 节点定义。即便是包含并行采集、循环与多路分支的复杂业务（如跨境电商选品上架全流程）也能一次生成。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目介绍页 | https://lingyichen-ai.github.io/workflow-skill/ |
| 中文文档 | https://github.com/LingyiChen-AI/workflow-skill/blob/main/README.zh-CN.md |

## 🖼️ 项目图片

![导入 Coze 后的金融研报工作流](https://lingyichen-ai.github.io/workflow-skill/img/01.webp)

![跨境电商智能选品上架完整工作流](https://lingyichen-ai.github.io/workflow-skill/img/02.webp)

![AI 生成 Dify 工作流](https://lingyichen-ai.github.io/workflow-skill/img/04.webp)

## 💡 使用心得

- **先说清输入输出和分支条件**：在提示词里明确起点入参、需要并行或循环的环节以及最终输出结构，生成的复杂工作流导入后基本只需填上自己的插件/模型配置就能跑通。
- **跨平台迁移思路更轻松**：同一套业务需求可以分别用 `/coze-workflow` 和 `/dify-workflow` 生成两份工作流，快速对比落地效果。

## 接入或使用示例

```bash
# 克隆仓库并将三个 Skill 复制到 Claude Code skills 目录
git clone https://github.com/LingyiChen-AI/workflow-skill.git /tmp/workflow-skill
cp -r /tmp/workflow-skill/skills/coze-workflow ~/.claude/skills/
cp -r /tmp/workflow-skill/skills/dify-workflow ~/.claude/skills/
cp -r /tmp/workflow-skill/skills/comfyui-workflow ~/.claude/skills/
```

随后在 Claude Code 中使用对应命令即可生成可导入文件：

```text
/coze-workflow 生成一个金融研报自动检索、摘要与要点提取工作流
/dify-workflow 生成一个带知识库检索与多路意图路由的客服工作流
/comfyui-workflow 生成一个图生视频工作流
```
