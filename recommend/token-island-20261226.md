# 在 MacBook 刘海里查看每个项目用了多少 Token

## 📌 项目信息

- **项目名称**：Leonezz/token-island
- **项目地址**：https://github.com/Leonezz/token-island
- **项目简介**：Token Island 从本机读取 Claude Code、Codex 等编程助手的用量记录，在 MacBook 刘海区按项目、模型和日期展示 Token 消耗与预估费用。
- **项目图片**：https://raw.githubusercontent.com/Leonezz/token-island/main/apps/cloud/public/landing/preview.png

## ✍️ 推荐理由

一天里用 Claude Code 改了两个项目，又用 Codex 跑了几轮测试，晚上发现 Token 用量比平时高。到底是哪个项目用得多？

把鼠标移到 MacBook 的刘海区，在 14 天柱状图上点选用量最高的那天，切到「Projects」就能看到各项目的用量。展开其中一项，还能分清有多少 Token 用于输入、输出或读取缓存。换到「Models」可以看当天用过哪些模型。

我是项目作者。Token Island 以 MIT 协议开源，在本机统计无需登录。费用按已知模型的公开单价估算，订阅用户的实际账单可能不同。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 交互演示 | [用示例数据试一下日期和项目切换](https://tokens.zhuwenq.cc/zh/) |
| 下载 | [适用于 Apple 芯片和 Intel Mac 的通用安装包](https://github.com/Leonezz/token-island/releases/latest) |
| 项目徽章 | [查看 Token Island 自己的用量徽章](https://tokens.zhuwenq.cc/u/leonezz/badge.svg?project=leonezz/token-island&metric=tokens) |

## 🖼️ 项目图片

![展开灵动岛后可查看近 14 天的用量和模型明细，图中为示例数据](https://raw.githubusercontent.com/Leonezz/token-island/main/apps/cloud/public/landing/preview.png)

## 使用示例

在 macOS 13 或更高版本的 Mac 上安装 Node.js（推荐 22.15 及以上版本），将 DMG 中的应用拖进「应用程序」后打开。默认会读取最近 30 天的本机记录。

如果想把某个项目的用量放到 GitHub README，可以选择开启云同步。用 GitHub 登录即开启同步，每日汇总包含模型和项目名称，新账号默认公开。只在本机查看时保持未登录即可。
