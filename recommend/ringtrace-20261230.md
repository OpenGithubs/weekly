# 从一条硅微环光谱里读出 Q 值

## 📌 项目信息

- **项目名称**：luyan3/ringtrace
- **项目地址**：https://github.com/luyan3/ringtrace
- **项目简介**：用 Python 拟合硅微环透射光谱中的谐振谷，逐条给出中心波长、线宽、加载 Q 值和拟合残差。

## ✍️ 推荐理由

看微环的透射光谱，很容易先注意到哪个谷最深。要判断加载 Q 有多高，得看这个谷有多窄。

打开[中文示例](https://luyan3.github.io/ringtrace/?lang=zh)，点最左边的谷，再点最右边的谷。第一个谷的线宽是 26.85 pm，加载 Q 约为 57,051。最后一个谷宽到 38.29 pm，加载 Q 降到了 40,970。同一个器件，不同谐振峰的 Q 值也会有差别。

我是 RingTrace 的维护者。为了方便复核，报告里保留了每个采样点和拟合曲线。切到归一化功率视图，可以看清半高宽的两个端点。再看下方的残差，就知道曲线在哪段偏离了原始采样。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文手册 | [怎样整理扫描数据和检查拟合](https://github.com/luyan3/ringtrace/blob/main/docs/zh-CN.md) |
| 在线示例 | [逐点查看七个谐振谷](https://luyan3.github.io/ringtrace/?lang=zh) |

## 🖼️ 项目图片

![RingTrace 的模拟扫描、局部拟合和残差](https://raw.githubusercontent.com/luyan3/ringtrace/main/docs/viewer.png)

## 接入或使用示例

网页展示的是预先算好的模拟数据。要自己复算，下载仓库，在项目根目录用 Python 3.10 或更新版本运行下面两行。

```sh
python -m pip install .
ringtrace demo -o demo --pdf
```

打开 `demo/resonances.csv`，对照第一行和最后一行的 `linewidth_pm` 与 `loaded_q`。换成自己的透射光谱时，用 `ringtrace fit` 读取 CSV，保留每个谷两侧的基线，输入功率用 dB 表示。
