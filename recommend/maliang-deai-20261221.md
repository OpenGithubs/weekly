# 5 场景本地去 AI 味扫描器、Fact-Lock v2 事实锁与 MCP Server：maliang-deai

## 📌 项目信息

- **项目名称**：Deng-m1/maliang-deai
- **项目地址**：https://github.com/Deng-m1/maliang-deai
- **项目简介**：面向小说、文章、学术论文、营销文案与技术文档的 MIT 开源本地去 AI 味套件，提供 5 场景零依赖扫描器、Fact-Lock v2 事实锚点锁、GitHub SARIF CI 门禁、Agent Skill 与独立 9 工具 TypeScript MCP Server。

## ✍️ 推荐理由

用大模型辅助写作时，常见两类痛点：一是成稿容易出现高频套路词与机械连接结构；二是整篇交回通用模型润色时，极易误改数字、引用编号、LaTeX 公式、代码块、CLI 参数或价格折扣。

`maliang-deai`（v0.2.0 / npm `@maliangwriter/deai-mcp` v0.2.1，MIT 协议）采用本地优先的「先扫描定位、再锁事实、后定向修改与核验」思路，值得开发者和创作者关注：

1. **5 大文体 Profile + 中英日韩自动识别**：覆盖 `fiction`（小说/剧本）、`article`（公众号/知乎/博客）、`academic`（学术论文/综述）、`marketing`（营销/PR）与 `tech`（技术文档/README）。学术模式自动遮罩 `[1]`/`(Author, 2024)` 引用与 LaTeX 公式，技术文档模式自动跳过代码块、行内代码与 `--flag` 参数，按行号输出改写热点。离线标定（618 章多模型合成中文小说对比 300 章真人网文）ROC-AUC 为 `0.9589`。
2. **Fact-Lock v2 事实锚点锁**：改写前按场景提取阿拉伯/中文数字、引用/DOI/图表编号、LaTeX 公式、代码块、行内代码、CLI 参数/环境变量/API 路径/版本号、价格折扣、URL 与对白引号，改写后逐项 diff 核验，防止改写误伤关键事实与代码。
3. **工作区批量体检与 GitHub SARIF 2.1.0 CI 门禁**：零依赖 Python 3.9+ CLI 支持 `--glob "**/*.md"` 目录扫描、`--changed-since HEAD~1` PR 增量扫描，以及输出 SARIF 2.1.0 直接接入 GitHub Actions Code Scanning。
4. **多客户端开箱集成**：支持 Vercel `skills.sh`（Claude Code / Cursor / Codex）、腾讯 WorkBuddy（SkillHub）、OpenClaw（ClawHub）、Cherry Studio、Trae、扣子（Coze）与 Dify。独立 TypeScript MCP Server（`npx -y @maliangwriter/deai-mcp`）免 Python 依赖，内置 5 个全程免 Key 离线的扫描与事实锁工具，以及 4 个可选的马良中文去 AI 味 API v1 工具（免费账号每月含 1,000 积分）。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://maliangwriter.com/developers/de-ai/ |
| 演示地址 | https://maliangwriter.com/tools/de-ai-rewrite/ |
| npm 包 | https://www.npmjs.com/package/@maliangwriter/deai-mcp |
| MCP 目录 | https://glama.ai/mcp/servers/Deng-m1/maliang-deai |
| 发行版本 | https://github.com/Deng-m1/maliang-deai/releases |

## 💡 使用心得

适合在写作或维护技术文档、论文和长篇连载时作为本地前置质检工具：先用 `scan_ai_tics.py` 定位高分段落，只修改热点段落，再用 `fact_diff.py` 核对数字、引用、LaTeX 公式、代码块或 CLI 参数是否完整保留，兼顾行文自然度与事实准确性。

## 接入或使用示例

### 1. 作为 Agent Skill 安装

```bash
# Claude Code / Cursor / Codex (skills.sh)
npx skills add Deng-m1/maliang-deai

# OpenClaw / ClawHub
clawhub install maliang-deai

# 腾讯 WorkBuddy / SkillHub
skillhub install maliang-deai
```

### 2. 本地零依赖 CLI 扫描与 Fact-Lock v2 核验

```bash
# 单文件扫描（自动识别 5 场景与中英日韩）
python3 scripts/scan_ai_tics.py README.md --mode auto

# 目录扫描与 GitHub SARIF 2.1.0 CI 门禁
python3 scripts/scan_ai_tics.py docs/ --glob "**/*.md"
python3 scripts/scan_ai_tics.py . --changed-since HEAD~1 --format sarif --fail-above 55

# Fact-Lock v2 改前提取与改后核验
python3 scripts/fact_diff.py paper.md --extract --mode academic
python3 scripts/fact_diff.py paper.md paper_edited.md --mode academic --diff
```

### 3. 独立 MCP Server 配置（零 Python 依赖，9 个工具）

```json
{
  "mcpServers": {
    "maliang-deai": {
      "command": "npx",
      "args": ["-y", "@maliangwriter/deai-mcp"]
    }
  }
}
```
