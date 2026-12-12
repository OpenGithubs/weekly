# AI 项目装在 D 盘，为什么 C 盘先满了？用 WheelBudget 在安装前算一遍

## 📌 项目信息

- **项目名称**　lyzh205/WheelBudget（作者自荐，MIT 开源）
- **项目地址**　https://github.com/lyzh205/WheelBudget
- **项目简介**　在安装 Python 依赖前，按盘估算 uv 缓存和虚拟环境各需要多少空间，还能预估把缓存移到安装盘是否有用。

## ✍️ 推荐理由

　　给 AI 项目装依赖时，D 盘明明还有空间，安装却可能在 C 盘报错。原因之一是 uv 先把安装包解压到缓存目录。缓存和虚拟环境如果分在两个盘上，同一份文件就可能各占一份空间。

　　WheelBudget 能读取公开 GitHub 仓库或本地锁文件。在支持 HTTP 分段请求的下载站点，它只需读取 wheel 末尾的 ZIP 目录，就能算出文件展开后的总大小。以 Windows x64、CPython 3.11 对应的 PyTorch 2.8.0 和 NumPy 2.2.6 为例，两个包压缩后共 242.49 MiB，展开后共 1.23 GiB。实测从这两个包中共读取 1.16 MiB，不含索引和锁文件流量。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 在线演示 | [切换缓存位置，比较两块盘的占用](https://lyzh205.github.io/WheelBudget/?lang=zh) |
| 中文文档 | [输入格式与估算范围](https://github.com/lyzh205/WheelBudget/blob/main/README.zh-CN.md) |
| 实测记录 | [三次 uv 安装及测试条件](https://github.com/lyzh205/WheelBudget/blob/main/docs/measurements.md) |
| 便携版 | [下载与校验文件](https://github.com/lyzh205/WheelBudget/releases/tag/v0.1.0) |

## 🖼️ 项目图片

![两个 wheel 共 242.49 MiB，展开后占 1.23 GiB](https://raw.githubusercontent.com/lyzh205/WheelBudget/main/docs/wheelbudget-zh.png)

## 💡 使用心得

　　打开示例，D 盘还剩 8 GiB，C 盘只剩 768 MiB，缓存盘差 495.74 MiB。点一下「放到安装盘」，就能看到同一组依赖可以装下。示例中的剩余空间是模拟值，切换选项不会移动本机文件。

　　估算只覆盖能测量的 wheel。它会单列无法测量的依赖，模型权重、源码编译所需空间还要另算。

## 接入或使用示例

　　准备好 Python 3.11 或更新版本，下载便携版 wheelbudget.pyz 后，在下载目录运行以下命令，再打开 demo.html 即可离线体验。

~~~sh
python wheelbudget.pyz --demo --html demo.html
~~~

　　本机已安装 uv 时，也可以直接检查使用 uv.lock 的公开仓库。

~~~sh
python wheelbudget.pyz https://github.com/openai/openai-agents-python --html report.html
~~~
