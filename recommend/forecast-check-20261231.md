# Forecast Check · 气温预报平均只差半度，为什么出门还是穿错衣服？

## 📌 项目信息

- **项目名称**：forecast-check
- **项目地址**：https://github.com/shengtenghou4-star/forecast-check
- **项目简介**：把气温预报和实测按城市、提前天数放在一起，分清预报通常偏冷还是偏热，以及一次通常会差几度。

## ✍️ 推荐理由

我做这个小工具，是想把两种容易混在一起的误差放在同一张表里。假设连续两天，一天预报偏高 1°C，另一天偏低 2°C。把正负号保留下来，平均偏差只有 −0.5°C。可对每天出门的人来说，两次相差的幅度平均是 1.5°C。

## 🔗 相关链接

| 类型 | 链接 |
|---|---|
| 直接体验 | [浏览器打开 Forecast Check](https://shengtenghou4-star.github.io/forecast-check/) |
| 使用说明 | [输入格式、去重规则与计算公式](https://github.com/shengtenghou4-star/forecast-check#readme) |

## 🖼️ 项目图片

![气温预报复盘界面](https://raw.githubusercontent.com/shengtenghou4-star/forecast-check/main/preview.png)

## 接入或使用示例

打开页面，选虚构城市 Luma，先选提前 1 天，再选提前 3 天。用内置数据可以手算验证。

| 提前天数 | 两次预报减实测（°C） | 平均偏差（°C） | 平均绝对误差（°C） |
|---|---|---:|---:|
| 1 | +1、−2 | −0.50 | 1.50 |
| 3 | +2、+2 | +2.00 | 2.00 |

两组日期并不完全相同。这四条合成记录用来解释指标，无法据此评价某家气象服务的准确率。

换用自己的 CSV 时，可以检查哪些行因缺测、重复或单位错误被排除。文件在浏览器本地处理，可离线使用。作者自荐，使用 Codex 辅助开发与整理示例。
