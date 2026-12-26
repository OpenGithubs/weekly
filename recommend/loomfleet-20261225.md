# 让另一台电脑的 OpenCode 接单 · Loomfleet

## 📌 项目信息

- **项目名称**：xiyuan748-netizen/loomfleet
- **项目地址**：https://github.com/xiyuan748-netizen/loomfleet
- **项目简介**：项目保留在一台电脑，其他电脑用各自的 Agent 和文件工具接单，结果回到原电脑复核、合并。
- **项目图片**：https://xiyuan748-netizen.github.io/loomfleet/preview-zh.png

## ✍️ 推荐理由

我是项目作者。最初想解决的是几台电脑上的工具不一样，项目文件却只有一份。比如，主力机上有项目，另一台 Mac 的终端已经配好了 OpenCode。只需要对方改一份说明时，希望选中文件就能派过去，模型配置也留在那台机器。

Loomfleet 把队列和控制台放在项目所在的电脑。可信局域网内，执行端通过一次性邀请加入。可以指定某台机器的 OpenCode，也可以让不同机器上的 Agent 拆分、执行、复核任务。文件变化会在写入前检查，用户可以先看差异，或明确授权自动交付。

表格查询、查重、翻译键检查等任务用内置工具就能做。下面的示例可以只用一台电脑体验三个执行进程如何领取工作、回传结果，不需要模型账号。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文文档 | [安装和跨电脑配对](https://github.com/xiyuan748-netizen/loomfleet/blob/main/docs/getting-started.zh-CN.md) |
| 演示地址 | [四行订单的交互示例](https://xiyuan748-netizen.github.io/loomfleet/zh/) |
| 桌面和安卓下载 | [0.5.8 预览版](https://github.com/xiyuan748-netizen/loomfleet/releases/tag/v0.5.8) |
| 相关讨论 | [试用反馈](https://github.com/xiyuan748-netizen/loomfleet/discussions/1) |

## 🖼️ 项目图片

![Loomfleet 在本地检查四行订单，定位缺少的数量和地区](https://xiyuan748-netizen.github.io/loomfleet/preview-zh.png)

## 接入或使用示例

最简单的体验是打开演示地址，运行检查，再试修正后的数据。页面在浏览器里运行。装有 uv 的电脑还可以用下面的命令启动真实的本机总控和三个执行进程。首次使用会下载预览版和依赖。

```sh
uvx --from https://github.com/xiyuan748-netizen/loomfleet/releases/download/v0.5.8/loomfleet-0.5.8-py3-none-any.whl loomfleet demo --orders
```

分别找出订单 1002 的数量空值、1003 的缺列，再核对源文件摘要。结束后临时项目自动清理。实际跨电脑协作需要设备间有可达的网络路径。当前版本适合先用可信设备和示例文件试跑。
