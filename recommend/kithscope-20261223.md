# 按容器排查 Kubernetes Pod 内存占用：Kithscope

## 📌 项目信息

- **项目名称**：zchen654/kithscope
- **项目地址**：https://github.com/zchen654/kithscope
- **项目简介**：开源 Kubernetes 桌面客户端。可以跨命名空间按内存用量找出 Pod，再查看各容器的用量、资源限制和日志。
- **项目图片**：https://zchen654.github.io/kithscope/guides/pod-memory/containers.png

## ✍️ 推荐理由

我是 Kithscope 的维护者。排查内存占用时，我想先弄清两个问题。哪个 Pod 用得最多？在这个 Pod 里，业务容器和边车容器又各用了多少？

在下面的模拟集群里，10,000 个 Pod 分布在 120 个命名空间。点一下 Memory，排在首位的 Pod 用了 3 GiB。打开详情后能看到，业务容器只用了 220 MiB，采集遥测数据的 `otel-agent` 占了约 93%。只看 Pod 的总量，很容易把排查方向放在业务代码上。

Kithscope 用 Rust 处理 Kubernetes API 请求，Mac 版使用原生界面。项目采用 Apache-2.0 协议，无需注册 Kithscope 账号。Mac 版支持 macOS 14 及以上的苹果芯片设备，Windows 和 Ubuntu 版仍处于实验阶段。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 项目主页 | [Kithscope](https://zchen654.github.io/kithscope/) |
| 安装包 | [v0.2.0](https://github.com/zchen654/kithscope/releases/tag/v0.2.0) |
| 排查示例 | [用 kubectl 和 Kithscope 对照查看容器用量](https://zchen654.github.io/kithscope/guides/pod-memory/) |

## 🖼️ 项目图片

![模拟集群里两个容器的实际用量、请求值和上限](https://zchen654.github.io/kithscope/guides/pod-memory/containers.png)

## 使用示例

1. 选择一个有权查看 Pod 和资源指标的开发环境，导入对应的 kubeconfig。
2. 打开 Pods，选择命名空间范围，点击 Memory。再次点击会反向排序，第三次点击恢复原顺序。
3. 打开一行，在 Overview 的 Containers 下查看每个容器的用量。也可以用 `kubectl top pod -n 命名空间 Pod名称 --containers` 交叉核对。

集群需要提供资源指标。两次查询的采样时间可能不同，单次读数也无法判定是否存在内存泄漏。
