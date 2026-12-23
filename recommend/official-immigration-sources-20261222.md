# official-immigration-sources：32 国官方移民与签证门户清单、防钓鱼域名白名单与 RSS 订阅源

## 📌 项目信息

- **项目名称**：runwhere-org/official-immigration-sources
- **项目地址**：https://github.com/runwhere-org/official-immigration-sources
- **项目简介**：面向个人申请者、研究者与开发者的开放数据集，收录 32 个国家/地区的 297 个一级政府官方入口、290 个防钓鱼核验官方域名白名单与 58 个政府新闻 RSS 订阅源（OPML 2.0），提供标准 CSV / JSON / OPML 文件与每日自动化巡检。

## ✍️ 推荐理由

在检索各国工作签证、居留许可、学历认证或入籍规定时，常见三个现实问题：

1. **仿冒网站与过时攻略混杂**：搜索结果首页经常排满商业代办或高仿电子签网站，普通读者很难一眼分辨某个链接究竟是不是各国政府官网；
2. **职能入口分散**：同一国家的签证、居留审批、紧缺职业清单、学历认证、地址税号登记与现行法规往往分属 5–6 个不同部委网站；
3. **官方政策动态难订阅**：许多政府门户只发网页公告或隐藏了 RSS 地址，需要人工反复刷新。

`official-immigration-sources` 将 32 个国家/地区核验过的政府官网门户整理成结构化仓库，解决上述基础入口问题：

- **297 个一级政府门户按 6 类公共职能分组**：涵盖移民与居留主管机关（`immigration`）、外交领事与签证（`consular_visa`）、劳动与工作许可（`labour_work`）、学历认证与人才/留学（`recognition_talent`）、民事登记/税务/边检（`civil_registration`）以及法律法规与官方公报（`legislation_news`）；
- **290 个官方域名防钓鱼白名单（`data/official-domains.json`）**：支持直接按域名反查所属国家与主管职能，可用于浏览器扩展、审核脚本或 AI 问答系统的来源白名单校验；
- **58 个已核验政府新闻 RSS（`feeds/official-news.opml`）**：支持一键导入 NetNewsWire、Feedly、Inoreader、FreshRSS、Miniflux 等阅读器，持续追踪官方政策公告；
- **确定性产物与每日巡检**：由 `countries/<cc>.json`（配套 JSON Schema Draft 2020-12）自动生成 `data/portals.csv`、`data/portals.json`、`data/official-domains.json` 与 `feeds/official-news.opml`，并配置每日 GitHub Actions 链接健康检查；数据采用 CC BY 4.0 许可，校验与构建脚本采用 MIT 许可。

> 维护者声明：本项目由 RunWhere（`runwhere-org`）团队开源维护。本仓库仅收录公开政府门户、官方域名与新闻订阅地址，不构成法律意见，具体申请资格与最新条款请以各国主管机关原文为准。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 分国别目录 | [32 国/地区可读清单（countries/README.md）](https://github.com/runwhere-org/official-immigration-sources/blob/main/countries/README.md) |
| 官方新闻 RSS | [58 个政府源 OPML 2.0（feeds/official-news.opml）](https://github.com/runwhere-org/official-immigration-sources/blob/main/feeds/official-news.opml) |
| 配套索引仓库 | [runwhere-org/global-immigration-index](https://github.com/runwhere-org/global-immigration-index)（2026–2027 政策变动追踪、32 国路线图索引与紧缺职业开放数据） |
| 在线路线图 | [RunWhere 32 国身份路线图](https://runwhere.org/roadmaps/) |
| 政策新闻订阅 | [RunWhere 政策动态 RSS](https://runwhere.org/news/rss.xml) |

## 💡 使用心得

仓库不需要申请 API Key 或登录即可通过 GitHub Raw 地址直接读取 JSON / CSV / OPML 文件：

- 个人规划留学、工作或移居时，可以直接先对照分国别清单进入政府官网原文，或用白名单核实收到的签证申请链接域名；
- 信息整理者和开发者可以直接用 `data/portals.csv` 做多国数据对照，或把 `feeds/official-news.opml` 导入自建 RSS 阅读器做政策变更监测。

## 接入或使用示例

### 1. 用 `curl` + `jq` 核验域名是否属于官方白名单

```bash
# 核验日本法务省/出入国在留管理厅官方域名
curl -sL https://raw.githubusercontent.com/runwhere-org/official-immigration-sources/main/data/official-domains.json \
  | jq '.domain_map["moj.go.jp"]'

# 核验澳大利亚内政部移民门户域名
curl -sL https://raw.githubusercontent.com/runwhere-org/official-immigration-sources/main/data/official-domains.json \
  | jq '.domain_map["immi.homeaffairs.gov.au"]'
```

### 2. 用 Python 筛选指定国家的官方门户列表

```bash
python3 - <<'PY'
import csv, urllib.request

url = "https://raw.githubusercontent.com/runwhere-org/official-immigration-sources/main/data/portals.csv"
rows = csv.DictReader(urllib.request.urlopen(url).read().decode("utf-8").splitlines())
for r in rows:
    if r["country"] == "JP":
        print(f"{r['role']:20s} {r['agency_name_zh']} -> {r['url']}")
PY
```
