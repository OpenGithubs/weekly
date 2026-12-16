# 项目短标题:Health Vietnam，15 语言循证健康参考目录、5 套临床 Agent Skills 与零鉴权远程 MCP

## 📌 项目信息

- **项目名称**：healthvietnam/healthvietnam.com（作者自荐，开源文档与 Skills 采用 CC BY 4.0 协议）
- **项目地址**：https://github.com/healthvietnam/healthvietnam.com
- **项目简介**：面向公众与 AI Agent 的开源多语言健康参考目录，提供 5 套可安装的 `SKILL.md` 临床/营养技能包、零鉴权远程 Streamable HTTP MCP 服务（`https://healthvietnam.com/mcp`）以及 16 款核心免费本地隐私计算器（Web 端共 41 款工具，MCP/API 提供 37 个无状态计算接口），覆盖 15 种语言。

## ✍️ 推荐理由

开发医疗与营养类的 AI 助手或信息检索工具时，开发者经常遇到三个痛点：

1. **亚洲人群阈值与医院单位差异**：欧美工具常直接使用西方 BMI 切点，而亚洲人群需要适配 WHO Asia-Pacific 标准（BMI ≥23 超重 / ≥25 肥胖），同时东南亚及中文地区医院检验单普遍采用国际单位制（`mmol/L`、`µmol/L`、`g/L`）与 `mg/dL` 混用；
2. **隐私边界与零鉴权接入难度**：健康计算工具往往强制登录或上传敏感检验指标，而多数 MCP Server 需要申请 API Key 或本地配置复杂运行环境；
3. **跨语言科普与规范引用**：中文、越南语、泰语、印尼语、高棉语、老挝语、缅甸语等多语种循证健康参考与结构化知识图谱长期稀缺。

Health Vietnam 采用轻量、透明的混合开源形态来解决这些问题：

1. **5 套开箱即用的 `SKILL.md` Agent Skills（Pure Markdown）**：覆盖循证医学问答（`medical-qa-research`）、常规检验单解读（`lab-result-interpreter`，支持 HbA1c、血脂、CKD-EPI 2021 eGFR、FIB-4、HOMA-IR 及 `mmol/L` ↔ `mg/dL` 换算）、WHO 亚太营养与 GLP-1 蛋白规划（`nutrition-and-diet-planner`）、母婴睡眠心血管健康（`maternal-and-family-wellness`）及东南亚多语言导航（`sea-multilingual-health-navigator`），兼容 Claude Code、Cursor、Codex、Antigravity 等工具；
2. **零鉴权远程 MCP 与 OpenAPI 3.1**：直接连接 `https://healthvietnam.com/mcp`（Streamable HTTP，无需 API Key 或注册），提供 `search_medical_guides`、`calculate_health_metric`、`get_clinical_methodology`、`list_health_topics`、`get_medical_knowledge_graph` 等只读工具与 37 个无状态计算接口；
3. **16 款核心临床计算器（Web 共 41 款全浏览器本地工具）**：全部在用户浏览器本地运算，不上传健康数据，同时提供完整中文目录（[`locales/zh/README.md`](https://github.com/healthvietnam/healthvietnam.com/blob/main/locales/zh/README.md)）与 OpenAI/Claude/Cursor 提示词包；
4. **严格信息边界与 CERN Zenodo 归档**：明确标注仅供科普与健康参考、非临床诊断用途（informational / non-diagnostic），并附 CERN Zenodo DOI（`10.5281/zenodo.25181432`）。

> 注：仓库中的 15 语言参考文档、2,235+ 结构化指南与 5 套 `SKILL.md` 均以 CC BY 4.0 开源于 GitHub；线上 Web 计算器与托管远程 MCP 服务由 `healthvietnam.com` 免费提供，后端服务源码未公开。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文目录 | https://github.com/healthvietnam/healthvietnam.com/blob/main/locales/zh/README.md |
| Agent Skills | https://github.com/healthvietnam/healthvietnam.com/blob/main/skills/README.md |
| 远程 MCP 文档 | https://github.com/healthvietnam/healthvietnam.com/blob/main/mcp/README.md |
| 临床计算器清单 | https://github.com/healthvietnam/healthvietnam.com/blob/main/HEALTH-CALCULATORS.md |
| Zenodo 归档 | https://doi.org/10.5281/zenodo.25181432 |
| 在线计算器集合 | https://healthvietnam.com/zh/tools |

## 💡 使用心得

无论是给 Claude Code / Cursor 配置健康与检验单位换算辅助技能，还是做多语言医学 RAG / 知识图谱实验，都无需申请任何 Key 即可在 10 秒内完成本地技能安装或远程 MCP 连通测试。

## 接入或使用示例

```bash
# 1. 一键安装全部 5 套临床与营养 Agent Skills
npx skills add healthvietnam/healthvietnam.com

# 2. 在 Claude Code 中直连零鉴权远程 MCP
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

Cursor / VS Code MCP 配置示例（`.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```
