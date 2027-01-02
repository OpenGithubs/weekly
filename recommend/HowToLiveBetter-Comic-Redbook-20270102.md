# 从漫画发布到用户兴趣分析：HowToLiveBetter-Comic-Redbook

## 📌 项目信息

- **项目名称**：ZhishaBai-web/HowToLiveBetter-Comic-Redbook
- **项目地址**：https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook
- **项目简介**：将《高性价比人生指南》改编为漫画，在小红书发布后用创作者后台数据分析不同选题的传播表现与受众兴趣，提供一套可复现的低成本调研案例。
- **项目图片**：https://raw.githubusercontent.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/main/redbook_analysis/image_attachments/cover/项目开发流程图.png

## ✍️ 推荐理由

一组漫画发到小红书后，哪些选题更容易被看到？看得久的读者，也更愿意互动或关注吗？我把《高性价比人生指南》做成漫画，一方面让长篇文字更容易读，另一方面用同一系列的笔记观察不同主题的传播表现。项目收录了 43 篇笔记的累计数据，其中 37 篇还保留了各自发布后约 14 天的详细数据，可从单篇、主题组合和整体三个层次查看。

仓库公开了漫画成品、可公开共享的 Excel 明细、分析报告，以及漫画生成、数据整理和可视化的 Python 脚本。分析环节借鉴 SDD（规范驱动开发）：用规范和任务清单约定分析口径，再对照原始表格和图表核对 AI 生成的分析草稿。对于想复盘选题、了解受众兴趣，或为细分需求寻找初步线索的创作者和独立开发者，可以直接从附带的数据开始，不必先发布一轮内容。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [项目 README](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/README.md) |
| 漫画成品 | [Markdown](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/Comic_adaptation/《高性价比人生指南》漫画版.md) · [PDF](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/Comic_adaptation/《高性价比人生指南》漫画版.pdf) |
| 分析报告 | [Markdown](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/redbook_analysis/基于《人生指南》对小红书用户兴趣的分析.md) · [PDF](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/redbook_analysis/基于《人生指南》对小红书用户兴趣的分析.pdf) |
| 演示地址 | [用户兴趣三维图谱](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/redbook_analysis/analysis_data/combination/笔记-兴趣三维图谱.html)（下载 HTML 后用浏览器打开） |
| 数据与图表 | [分析数据](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/tree/main/redbook_analysis/analysis_data) · [分析图表](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/tree/main/redbook_analysis/image_attachments) |
| Python 脚本 | [数据分析与可视化](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/tree/main/project_code/analysis_code) · [漫画生成](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/tree/main/project_code/comic_code) |
| 相关仓库 | [刘宇航《高性价比人生指南》](https://github.com/eternity4719/HowToLiveBetter) |

## 🖼️ 项目图片

![项目开发流程图](https://raw.githubusercontent.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/main/redbook_analysis/image_attachments/cover/项目开发流程图.png)

## 💡 使用心得

复盘时，我发现曝光、观看时长、互动和新增关注并不总是同步。建议先想清楚要回答的问题：想改进封面，就先看曝光和点击；想了解选题是否有助于涨粉，就把观看和新增关注放在一起看。样本只来自一个漫画系列，发布时间、观察时长和加热条件也不完全一致，因此这些差异适合用来提出下一轮验证的问题，不宜直接推广为平台规律或市场结论。

## 接入或使用示例

- **只复现图表**：从仓库获取[整体分析数据明细表](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/redbook_analysis/analysis_data/entirety/整体分析数据明细表.xlsx)，安装 [Python 依赖](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/project_code/requirements.txt)，在 [`overall_analysis.py`](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/project_code/analysis_code/entirety_code/overall_analysis.py) 中修改输入和输出路径后运行，即可生成整体分析图表，无需调用模型 API。
- **复现完整流程**：按 [README 的复现说明](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/README.md#33-如何复现)生成漫画并手动发布，再用后台数据做单篇分析、主题汇总和图表对比，最后按 SDD 规范核对报告。涉及 AI 的步骤需配置自己的 API 凭据。

**来源与授权**：漫画为非官方改编，参考刘宇航《高性价比人生指南》2026 年 10 月 7 日版。本项目的漫画、Excel 源数据和分析报告采用 [CC BY 4.0](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/LICENSE)，源代码采用 [MIT](https://github.com/ZhishaBai-web/HowToLiveBetter-Comic-Redbook/blob/main/LICENSE-CODE)。
