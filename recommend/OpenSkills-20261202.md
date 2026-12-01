# 三层渐进披露开源 Agent Skill 框架：OpenSkills SDK

## 📌 项目信息

- **项目名称**：LingyiChen-AI/OpenSkills
- **项目地址**：https://github.com/LingyiChen-AI/OpenSkills
- **项目简介**：开源的 Python Agent Skill 框架，实现「元数据常驻 → 指令按需加载 → 脚本沙箱执行」三层渐进披露架构，支持多模型与 AIO Sandbox 隔离执行。

## ✍️ 推荐理由

在自研 AI Agent 应用中，如果把几十个工具的详细文档一次性塞进 System Prompt，不仅 token 开销巨大，还会导致模型注意力分散。OpenSkills SDK 在 Python 生态中实现了清晰的 **三层渐进披露（Progressive Disclosure）** 架构：第一层仅常驻极简元数据用于意图发现；第二层在命中对应 Skill 后再按需加载 `SKILL.md` 正文指令；第三层则根据 `explicit / implicit / always` 模式由大模型按条件加载 `references/` 参考资料并触发脚本执行。

在执行安全方面，OpenSkills 支持对接 `AIO Sandbox` 将 Skill 附带的脚本放进隔离沙箱运行，自动安装依赖并完成输入输出文件同步。项目采用 Apache-2.0 协议开源并已发布至 PyPI，兼容 OpenAI、Azure OpenAI、Ollama、Together、Groq、DeepSeek 等多模型供应商，也支持多模态图片输入，适合需要在自有 Python Agent 中复用标准 `SKILL.md` 资产的开发者。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 项目介绍页 | https://lingyichen-ai.github.io/openskills/ |
| PyPI 包地址 | https://pypi.org/project/openskills-sdk/ |
| AIO Sandbox | https://github.com/agent-infra/aio-sandbox |

## 💡 使用心得

- **复用现有 `SKILL.md` 资产门槛极低**：只需把标准 Markdown 技能目录交给 `create_agent`，框架会自动扫描元数据与 `references/` 资料，不需要为每个技能手写繁琐的 Function Calling Schema。
- **生产环境建议开启 AIO Sandbox**：涉及数据分析、文件转换或外部脚本执行的 Skill，放到沙箱里跑可以避免污染宿主机环境并省去手动管理依赖的麻烦。

## 接入或使用示例

```bash
# 通过 pip 安装
pip install openskills-sdk
```

安装后在 Python 中指定本地 Skill 目录与大模型配置即可创建具备自动技能匹配能力的 Agent：

```python
from openskills import create_agent

agent = create_agent(
    skills_dir="./skills",
    model="gpt-4o",
)
response = agent.chat("帮我用合适的技能处理这份数据")
print(response)
```
