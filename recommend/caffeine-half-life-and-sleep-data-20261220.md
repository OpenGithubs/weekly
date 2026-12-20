# 咖啡因半衰期与睡前截止时间开源数据集及 CLI：caffeine-half-life-and-sleep-data

## 📌 项目信息

- **项目名称**：carrabre/caffeine-half-life-and-sleep-data
- **项目地址**：https://github.com/carrabre/caffeine-half-life-and-sleep-data
- **项目简介**：基于 EFSA（2015）咖啡因代谢半衰期与 MAFF/MEXT/USDA/CSPI 官方数据的 31 种饮品咖啡因开放数据集（CSV/JSON，CC-BY-4.0）、零依赖 Python 3 睡前截止时间 CLI 及可打印参考图。
- **项目图片**：https://github.com/carrabre/caffeine-half-life-and-sleep-data/releases/download/v1.0.0/caffeine-half-life-bedtime-chart.png

## ✍️ 推荐理由

很多人下午喝完咖啡、抹茶或瓶装茶后晚上睡不着，但网上的“几点后别喝咖啡”大多只是经验估算，缺乏可溯源的饮品咖啡因数据与不同代谢速度的量化对比。

**caffeine-half-life-and-sleep-data** 以 `CC-BY-4.0` 协议开源了三份可直接用于数据分析、健康/睡眠工具开发和量化自我的结构化表格，并附带零第三方依赖的 Python 3 命令行计算器与完整性校验脚本：

- **全量溯源饮品表（`data/caffeine-drinks.csv` & `.json`，31 种饮品）**：涵盖冷萃咖啡、美式、双份浓缩、1–4 g 抹茶、玉露/煎茶/焙茶/玄米茶、日本便利店瓶装茶及 0 mg 晚间谷物茶（麦茶、荞麦茶），每条数据均对应 MAFF、MEXT（条目 16035）、USDA SR28、CSPI 或厂商官方营养标示。
- **EFSA 药物代谢衰减矩阵（`data/efsa-half-life-decay-matrix.csv`，128 行）**：覆盖 0–24 小时 32 个时间点与 4 档半衰期模型（EFSA 2015 健康成人 2 h 快速 / 4 h 常见 / 8 h 慢速，以及 Knutti et al. 1982 孕晚期 10.5 h 参考曲线）。
- **睡前截止时间排期表（`data/bedtime-cutoff-schedule.csv`，124 行）**：31 种饮品 × 4 档睡前残留上限（15 / 25 / 50 / 100 mg），给出精确的睡前间隔小时数与 23:00 入睡对应的最晚饮用时刻。
- **零依赖 Python 3 CLI 与验证器**：`scripts/caffeine_cutoff.py` 支持自定义入睡时间、饮用时间、残留上限及 `--json` 输出；`scripts/validate_data.py` 自动校验 CSV/JSON 一致性与指数衰减数学精度。
- **`v1.0.0` 可打印图表**：Release 直接提供 1600×2000 PNG 墙图与 US Letter 矢量 PDF，方便打印张贴或参考。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/carrabre/caffeine-half-life-and-sleep-data#readme |
| Release 下载（PNG / PDF） | https://github.com/carrabre/caffeine-half-life-and-sleep-data/releases/tag/v1.0.0 |
| 专题背景文章 | https://www.prefecturestea.com/learn/matcha-before-bed |

## 🖼️ 项目图片

![Caffeine Half-Life & Bedtime Cutoff Reference Chart](https://github.com/carrabre/caffeine-half-life-and-sleep-data/releases/download/v1.0.0/caffeine-half-life-bedtime-chart.png)

## 💡 使用心得

适合开发者在构建睡眠追踪、健康看板、习惯打卡或营养分析项目时直接引入 CSV/JSON 数据，也适合日常在终端里快速核对“下午三点喝一杯手冲或抹茶，十一点睡觉时体内还剩多少毫克咖啡因”。所有数值定位为科普与数据参考，不构成医疗建议。

## 接入或使用示例

```bash
# 克隆仓库并运行零依赖数据校验
git clone https://github.com/carrabre/caffeine-half-life-and-sleep-data.git
cd caffeine-half-life-and-sleep-data
python3 scripts/validate_data.py

# 计算 23:00 入睡、睡前残留 <= 25 mg 条件下，2 g 抹茶的最晚饮用时间
python3 scripts/caffeine_cutoff.py --drink matcha-2g --bedtime 23:00 --ceiling 25

# 查询 15:00 喝一杯 USDA 标参考美式（95 mg）到 23:00 的剩余咖啡因（JSON 输出）
python3 scripts/caffeine_cutoff.py --drink drip-coffee-usda --bedtime 23:00 --drink-time 15:00 --ceiling 25 --json
```
