---
name: weekly-recommend-sync
description: 将 recommend/ 新 PR 合并的推荐文件同步到 Readme.md 和 recommedlist-Readme.md. Use when the user asks to add latest projects, sync new recommends, or update the two list files from recommend/ directory.
---

# Weekly Recommend Sync

每天（或用户触发时）将 `recommend/` 目录里新提交的项目推荐文件，同步到两个索引文件：

- **首页** `Readme.md` → 「最新推荐-展示近10条」表格，始终只保留最新 10 条
- **总列表** `recommedlist-Readme.md` → 完整表格，维护总行数计数（`(N个)`）

不触碰「作者热门推荐」、期刊汇总、贡献者名单等区块。

## 触发条件

以下请求都应当触发本 skill：

- 「同步/更新推荐列表」「增加最新项目」「整理 skill」
- 点名修改 `Readme.md` + `recommedlist-Readme.md` 并从 `recommend/` 读取内容
- 明确给出新增文件名（如 `recommend/foo-20261218.md`）

## 执行步骤

### 1. 确定增量

```bash
cd /opt/projects/weekly
git fetch origin
# 推荐文件 = recommend/ 下所有 .md（排除 README.md）
# 推荐日期 = 文件名末尾 YYYYMMDD，或优先项目 commit 时间（见规则）
git diff origin/main...HEAD --name-only -- 'recommend/*.md'  # 自上次拉取后新增
```

如果用户明确给出了文件名，直接用给出的文件，跳过 git 对比。

### 2. 解析每个推荐文件

每个 `recommend/<name>-<YYYYMMDD>.md` 解析出以下字段：

| 表格列 | 来源 |
| --- | --- |
| 推荐日期 | 项目默认分支最近一次 commit 的 UTC 日期（优先）；取不到时用文件名里的日期 |
| 项目名 | 文件一级标题；去掉开头的 `# ` |
| 推荐标签 | 按下方「标签生成规则」 |
| 项目地址 | `- **项目地址**：` 后的 URL |
| 分类 | 按下方「分类规则」 |
| 项目介绍 | `- **项目简介**：` 内容，控制在 40 字左右 |
| 详情页 | `recommend/<原文件名>` |

项目地址和项目简介若缺失，从推荐理由首段补全。

### 3. 标签生成规则

热度标签根据 stars / 社区反馈 / 推荐文案措辞选择，**不是每次都打**：

- `潜力` — 默认
- `人气` — 有一定关注但未爆
- `热门` — 社区关注度高、热度持续提升
- `高热` — 短期获得大量关注、有传播效应
- `爆款` — 明确爆款、社区热度突出

活跃标签：

- `社区活跃` — 推荐文案明确提到有较多 Star / Fork / 讨论
- `项目活跃` — 文案提到近期迭代、版本发布、维护活跃

首次添加项目时，从推荐文案里提取线索打标签；后续如社区热度变化，以人工修改为准，skill 不自动覆盖。

### 4. 分类规则

以下分类够用就好，**不要每次都发明新分类**：

`AI Agent 工具` · `AI MCP` · `AI 编程工具` · `大模型训练` · `大模型推理` · `AI 视频创作` · `AI 写作优化` · `AI 创意写作` · `AI 图像工作流` · `AI 教育学习` · `AI Agent 移动工具` · `MCP 与网页数据` · `MCP 与社区运营` · `AI 数据与趋势` · `AI Agent 工具` · `桌面下载工具` · `桌面自动化` · `浏览器自动化与测试` · `浏览器扩展` · `网络代理客户端` · `SaaS 脚手架与全栈开发` · `开发工具与版本管理` · `开发工具与内存管理` · `测试数据与质量校验` · `文件检查与数据校验` · `财务文档处理` · `财务数据分析` · `RSS 新闻聚合` · `音视频剪辑` · `macOS 专注工具` · `macOS 音乐工具` · `macOS 语音输入` · `macOS 金融工具` · `PDF 阅读` · `英语学习与拼写练习` · `无线互传工具` · `短视频工具` · `网页抓取` · `NLP 检索与去重` · `开源贡献工具` · `开源新手 Issue 雷达` · `SSH 与服务器运维` · `HarmonyOS 开发工具` · `Rust 迁移与测试` · `数学形式化工具` · `研究工具` · `知识库与笔记` · `隐私与数据安全` · `工作流引擎` · `实验管理与分析`

如果上面找不到，就在列表末尾追加，**保持分类命名统一、不重叠**。

### 5. 写入 Readme.md（首页近 10 条）

1. 定位 `## 最新推荐-展示近10条` 与 `## 作者热门推荐` 之间的表格
2. 把新项目按推荐日期倒序插入
3. 如果总行数超过 10，**从底部**移出多余的（最旧的），保持正好 10 条
4. 不动表头、分隔线、区块标题

### 6. 写入 recommedlist-Readme.md（总列表）

1. 更新顶部计数：`## 二、用户推荐项目列表 (N个)` → N+新增数
2. 新项目按推荐日期倒序插入顶部（紧挨表头下一行）
3. 已存在的项目**不要改动**，除非用户明确要求

### 7. 排序

两个表格都按「推荐日期」列倒序（新在上）。同一天的项目保持稳定顺序（文件名字母序或解析到的顺序即可）。

### 8. 提交验证

更新完后必须验证：

```bash
cd /opt/projects/weekly
# recommedlist-Readme.md 的计数文字 == 表格数据行数
echo "总数文字: $(grep -oP '\d+(?=个)' recommedlist-Readme.md | head -1)"
echo "表格行数: $(awk '/^\| 2026-/{c++} END{print c}' recommedlist-Readme.md)"

# Readme.md 首页只展示 10 条
echo "首页条数: $(awk '/^## 最新推荐-展示近10条/{flag=1; next} /^## 作者热门推荐/{flag=0} flag && /^\| 2026-/{c++} END{print c}' Readme.md)"

# git 状态
git diff --stat
```

计数和行数必须一致；首页必须是 10 条。

## 不做的事

- 不修改已有项目的条目（除非用户明确要求改推荐日期或换标签）
- 不自动生成 commit message；修改完只报告结果，由用户决定是否 commit
- 不改动「作者热门推荐」表格、期刊汇总、贡献者名单
- 不改动 `recommend/` 目录里的任何文件

## 示例提交说明（用户决定 commit 时参考）

```
docs: 同步 recommend/ 新增推荐到 Readme.md 和 recommedlist-Readme.md

- 新增 N 个项目: aaa, bbb, ccc
- 总计数从 X 更新为 Y
- 首页近 10 条同步更新
```
