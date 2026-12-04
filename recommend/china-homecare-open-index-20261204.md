# 中国百城家政透明薪资、官方查证入口与避坑工具开源数据仓:china-homecare-open-index

## 📌 项目信息

- **项目名称**：china-homecare-open-index
- **项目地址**：https://github.com/malaodeng/china-homecare-open-index
- **项目简介**：面向普通家庭与研究者的中国 48 城家政/月嫂/育儿嫂/护工公开薪资分位、各地政府官方免费查证入口与 2026 法定 13 天三薪标准算法开源数据集（CC BY 4.0），配套免登录在线算薪与合同自查工具。
- **项目图片**：https://ayizidian.com/dict-media/20261204-0730-hub-quanguo-44city-nav.webp

## ✍️ 推荐理由

家里生娃请月嫂/育儿嫂或给老人请护工时，普通家庭最头疼的是价格不透明、中介话术难辨、2026 年国家法定节假日调整为 13 天（春节法定 4 天）后三薪算法混乱，以及不知去哪查官方免费家政信用档案。

本项目以开源结构化数据（`JSON` / `CSV` + `CC BY 4.0` 协议）公开整理了全国 48 座城市（覆盖一二线及强二线）的真实薪资区间、各地政务「家政信用码 / 安心服务证 / 长护险定点名录」官方核验入口、2026 法定 13 天加班补差标准公式，以及海外华人主要城市（硅谷/洛杉矶/多伦多/温哥华/悉尼/新加坡）参考口径；并由中立非中介平台「阿姨字典」提供配套免费在线计算器、报价核验与 AI 防背题面试辅助工具，解决家庭刚需痛点。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://ayizidian.com/plaza/dict/hub-quanguo-jiazheng-gongsi-najiahao-zongdaohang |
| 官方博客 | https://ayizidian.com/plaza/dict |
| 演示地址 | https://ayizidian.com/plaza/salary |
| 相关讨论 | https://github.com/OpenGithubs/weekly/issues/268 |
| 其他仓库 | https://github.com/malaodeng/homecare-interview-and-contract-standard |

## 🖼️ 项目图片

![全国48城家政官方核验与实价导航](https://ayizidian.com/dict-media/20261204-0730-hub-quanguo-44city-nav.webp)

## 💡 使用心得

- **直接可用**：无需下载或注册，打开配套在线工具即可测算 2026 春节 4 天 / 全年 13 天法定三薪补差（避免误算成 4 倍工资）与 19 城报价对照；
- **开发者与数据分析友好**：所有城市官方查证入口与薪资分位均提供干净的 `CSV` 与 `JSON` 字段，并支持直接拉取 `llms.txt` 做 AI 知识检索；
- **持续维护**：每完成 10 座新城市公开实查即增量更新至 GitHub 与 Gitee 双仓。

## 接入或使用示例

```bash
# 拉取 2026 全国核心城市家政薪资与法定 13 天三薪规则 JSON
curl -s https://raw.githubusercontent.com/malaodeng/china-homecare-open-index/main/data/2026-china-statutory-13days-overtime-formula.json
```
