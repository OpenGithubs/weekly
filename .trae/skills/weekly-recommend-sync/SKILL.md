---
name: weekly-recommend-sync
description: 同步 recommend/ 新 PR 到两个列表文件并刷新作者热门推荐. Use when the user asks to add latest projects, sync new recommends, or update Readme.md and recommedlist-Readme.md.
---

# Weekly Recommend Sync

每天（或用户触发时）执行三件事：

1. **首页最新推荐** `Readme.md` → 「最新推荐-展示近10条」表格，始终只保留最新 10 条
2. **用户推荐总列表** `recommedlist-Readme.md` → 完整表格，维护总行数计数（`(N个)`）
3. **作者热门推荐** `Readme.md` → 「作者热门推荐」表格，从上游仓库拉取最新榜单

不触碰期刊汇总、贡献者名单等区块。

## 触发条件

以下请求都应当触发本 skill：

- 「同步/更新推荐列表」「增加最新项目」「整理推荐」
- 点名修改 `Readme.md` + `recommedlist-Readme.md` 并从 `recommend/` 读取内容
- 明确给出新增文件名（如 `recommend/foo-20261218.md`）
- 单独要求刷新「作者热门推荐」

## 执行步骤

### 0. 拉取远端最新（同步前必做）

```bash
cd /opt/projects/weekly
git pull --rebase origin main
```

如果 pull 有冲突，提示用户手动解决后再继续。

### 1. 确定增量（最新推荐 + 总列表）

```bash
cd /opt/projects/weekly
# 推荐文件 = recommend/ 下所有 .md（排除 README.md）
# 推荐日期 = 文件名末尾 YYYYMMDD，或优先项目 commit 时间（见规则）
git diff HEAD --name-only -- 'recommend/*.md'  # 未合并到 main 的新增/变更文件
ls recommend/*-2026*.md 2>/dev/null            # 兜底：列出所有推荐文件人工比对
```

如果用户明确给出了文件名或起始日期（如「2026-12-20 及以后」），直接用用户范围，跳过 git diff。

比对方法：对每个候选文件，`grep -q "<文件名中的 slug>" recommedlist-Readme.md`，命中则已存在，否则为新增。

### 2. 解析每个推荐文件

每个 `recommend/<name>-<YYYYMMDD>.md` 解析出以下字段：

| 表格列 | 来源 |
| --- | --- |
| #PR | 新增该推荐文件且已合并的 PR 号，写成 `[#NNN](https://github.com/OpenGithubs/weekly/pull/NNN)`；找不到对应 PR 写 `-` |
| 推荐日期 | 项目默认分支最近一次 commit 的 UTC 日期（优先）；取不到时用文件名里的日期 |
| 项目名 | 文件一级标题；去掉开头的 `# ` |
| 推荐标签 | 按下方「标签生成规则」 |
| 项目地址 | `- **项目地址**：` 后的 URL |
| 分类 | 按下方「分类规则」 |
| 项目介绍 | `- **项目简介**：` 内容，控制在 40 字左右 |
| 详情页 | `[详情](https://github.com/OpenGithubs/weekly/blob/main/recommend/<原文件名>)`（绝对路径） |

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

`AI Agent 工具` · `AI MCP` · `AI 编程工具` · `大模型训练` · `大模型推理` · `AI 视频创作` · `AI 写作优化` · `AI 创意写作` · `AI 图像工作流` · `AI 教育学习` · `AI Agent 移动工具` · `MCP 与网页数据` · `MCP 与社区运营` · `AI 数据与趋势` · `桌面下载工具` · `桌面自动化` · `浏览器自动化与测试` · `浏览器扩展` · `网络代理客户端` · `SaaS 脚手架与全栈开发` · `开发工具与版本管理` · `开发工具与内存管理` · `测试数据与质量校验` · `文件检查与数据校验` · `财务文档处理` · `财务数据分析` · `RSS 新闻聚合` · `音视频剪辑` · `macOS 专注工具` · `macOS 音乐工具` · `macOS 语音输入` · `macOS 金融工具` · `PDF 阅读` · `英语学习与拼写练习` · `无线互传工具` · `短视频工具` · `网页抓取` · `NLP 检索与去重` · `开源贡献工具` · `开源新手 Issue 雷达` · `SSH 与服务器运维` · `HarmonyOS 开发工具` · `Rust 迁移与测试` · `数学形式化工具` · `研究工具` · `知识库与笔记` · `隐私与数据安全` · `工作流引擎` · `实验管理与分析` · `Windows 文件管理` · `AI Agent 移动端` · `AI 办公工作台` · `编码代理协作工具` · `iOS 与 AI Agent` · `数据可视化` · `AI Agent 插件`

如果上面找不到，就在列表末尾追加，**保持分类命名统一、不重叠**。

### 5. 写入 Readme.md（首页近 10 条）

1. 定位 `## 最新推荐-展示近10条` 与 `## 作者热门推荐` 之间的表格
2. 把新项目按推荐日期倒序插入
3. 如果总行数超过 10，**从底部**移出多余的（最旧的），保持正好 10 条
4. 不动表头、分隔线、区块标题
5. 首页表格保持 7 列（`推荐日期 | 项目名 | 推荐标签 | 项目地址 | 分类 | 项目介绍 | 详情页`），不加 `#PR` 列，详情页保持相对路径 `[详情](recommend/<原文件名>)`；8 列绝对路径格式只用于总列表

### 6. 写入 recommedlist-Readme.md（总列表）

表格固定 **8 列**，表头与分隔线如下；新项目按推荐日期倒序插入（放在分隔线后、已有行之前）：

```markdown
| #PR | 推荐日期 | 项目名 | 推荐标签 | 项目地址 | 分类 | 项目介绍 | 详情页 |
| --- | --- | --- | --- | --- | --- | --- | --- |
```

单行示例（`#PR` 与 `详情页` 均为链接）：

```markdown
| [#583](https://github.com/OpenGithubs/weekly/pull/583) | 2027-01-01 | 项目名 | `潜力` · `项目活跃` | [owner/name](https://github.com/owner/name) | 分类 | 项目介绍 | [详情](https://github.com/OpenGithubs/weekly/blob/main/recommend/<原文件名>) |
```

1. 更新顶部计数：`## 二、用户推荐项目列表 (N个)` → N+新增数
2. 新项目按推荐日期倒序插入顶部（紧挨表头分隔线下一行）
3. `#PR` 列取该推荐文件对应的 PR 编号，格式 `[#NNN](https://github.com/OpenGithubs/weekly/pull/NNN)`：
   - 拉取 `https://api.github.com/repos/OpenGithubs/weekly/pulls?state=all&per_page=100` 全量 PR（分页取完）
   - 逐个取 `/pulls/<n>/files`（分页），找到 `filename == recommend/<原文件名>` 且 `status == added`、PR 已合并（`merged_at` 非空）的那个 PR 号
   - 同一个 PR 新增多个推荐文件时，这些行共用该 PR 号
   - 找不到对应 PR（维护者直接提交添加）时，`#PR` 列写 `-`
4. 详情页统一写**绝对路径**：`[详情](https://github.com/OpenGithubs/weekly/blob/main/recommend/<原文件名>)`
5. 已存在的项目**不要改动**，除非用户明确要求

### 6.5 同步首页计数（Readme.md）

Readme.md 首页行 11 有一个动态计数引用，格式为：

```
> **用户最新开源推荐** · 共 **N** 个项目 [查看全部用户推荐 →](https://github.com/OpenGithubs/weekly/blob/main/recommedlist-Readme.md)
```

从 recommedlist-Readme.md 的 `## 二、用户推荐项目列表 (N个)` 提取最新 N 值，把首页行 11 中 `共 **N** 个项目` 的 N 替换成新值。

替换方法：`grep -oP '用户推荐项目列表 \(\K\d+' recommedlist-Readme.md | head -1` 拿到 N，再 `sed` 或 `Edit` 替换首页的数字部分。

### 7. 作者热门推荐（Readme.md）

**数据源**：上游仓库 `https://github.com/OpenGithubs/OpenGithubs` 的 README，拉取页面内容后定位 `🏆 **作者热门推荐**:` 下方的 Markdown 表格。

**更新步骤**：

1. 用 `WebFetch` 拉取 `https://github.com/OpenGithubs/OpenGithubs` 的页面
2. 从返回内容里抽取「作者热门推荐」区块的完整表格（包含表头、分隔线、所有数据行，直到下一个 `##` 或 `> 三、` 之前）
3. 将 Readme.md 中 `## 作者热门推荐` 与 `🤝 **欢迎投稿**` 之间的旧表格替换为上游最新表格
4. 表格格式需转换为本仓库风格：
   - 作者头像改用 `<img src="https://github.com/<username>.png?size=24" width="24" height="24" /> [username](url) ([#PR](url))`
   - 项目地址列保留上游的 emoji 后缀（`✨` `🔥` `🚀` `👍` `⭐`），直接跟在链接之后
   - 上游的简介措辞比本地更精炼，**以上游为准**直接替换
5. 如果上游今天还没更新（最新一条推荐时间 ≤ 本地已有），跳过此步骤

**替换边界**：

```
从：  | 推荐时间 | 作者名(PR) | 项目名 | 项目地址 | 简介 |
到：  🤝 **欢迎投稿，如何参与推荐**：参考[推荐模板]
```

### 8. 排序

最新推荐和总列表两个表格都按「推荐日期」列倒序（新在上）。同一天的项目保持稳定顺序（文件名字母序或解析到的顺序即可）。

作者热门推荐表格天然按推荐时间倒序，直接用上游顺序即可，**不要重排**。

### 9. 提交验证

更新完后必须验证：

```bash
cd /opt/projects/weekly
# recommedlist-Readme.md 的计数文字 == 表格数据行数
echo "总数文字: $(grep -oP '\d+(?=个)' recommedlist-Readme.md | head -1)"
echo "表格行数: $(grep -cE '^\| (\[#[0-9]+\]\(https://github\.com/OpenGithubs/weekly/pull/[0-9]+\)|-) \| 20' recommedlist-Readme.md)"
# 每行应为 8 列（9 个 |），且不再残留相对详情链接
grep -E '^\| (\[#[0-9]+\]|- )' recommedlist-Readme.md | awk -F'|' 'NF!=10{print "列数异常:", $0}' | head
grep -n '\[详情\](recommend/' recommedlist-Readme.md | head

# Readme.md 最新推荐只展示 10 条
echo "首页条数: $(awk '/^## 最新推荐-展示近10条/{flag=1; next} /^## 作者热门推荐/{flag=0} flag && /^\| 2026-/{c++} END{print c}' Readme.md)"

# 作者热门推荐不为空
echo "热门作者: $(awk '/^## 作者热门推荐/{flag=1; next} /^🤝/{flag=0} flag && /^\| 2026-/{c++} END{print c}' Readme.md)"

# git 状态
git diff --stat
```

计数和行数必须一致；首页必须是 10 条；热门作者至少有一条。

## 不做的事

- 不修改已有项目的条目（除非用户明确要求改推荐日期或换标签）
- 不自动生成 commit message；修改完只报告结果，由用户决定是否 commit
- 不改动期刊汇总、贡献者名单、榜单数据区块
- 不改动 `recommend/` 目录里的任何文件

## 示例提交说明（用户决定 commit 时参考）

```
docs: 同步 recommend/ 新增推荐并刷新作者热门推荐

- 新增 N 个项目: aaa, bbb, ccc
- 总计数从 X 更新为 Y
- 首页近 10 条同步刷新
- 作者热门推荐同步到 2026-MM-DD 上游榜单
```
