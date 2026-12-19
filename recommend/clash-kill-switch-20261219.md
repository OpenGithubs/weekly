# Clash Kill Switch，切换模式先断流，指定应用先核验出口 IP

## 📌 项目信息

- **项目名称**　makelifeasier/Clash-Kill-Switch-SuperPower
- **项目地址**　[GitHub 仓库](https://github.com/makelifeasier/Clash-Kill-Switch-SuperPower)
- **项目简介**　Windows 11 上的 Clash Verge Rev 防直连工具。配套内核在改路由前先断流，还能为指定应用核验专用代理的出口 IP。

## ✍️ 推荐理由

我是这个项目的作者。代理进程正常、TUN 也还在，应用看到的公网 IP 仍可能发生变化。对只想让少数程序走固定出口的人来说，判断代理有没有掉线还不够。

开启严格出口保护后，服务会通过指定应用的专用代理核验出口。连续两次符合预期才放行。如果后续核验超时或 IP 不符，服务会尝试撤销许可并停止旧代理。核验有间隔，每次结果只代表该次观测。

需要保护整台电脑时，可用全局保护拦截绕过 TUN 的 IPv4 流量。在规则与全局保护间切换时，配套 Mihomo 内核等待服务确认断流后再变更路由，模式、TUN 和防火墙规则核验通过才恢复联网。

在同一台 Windows 11 电脑上对照测试 v1.5.3 和两版 v1.5.4 候选代码，12 次切换都保留了原节点，客户端、服务和核心均未重启。切换期间会短暂断网并关闭已有代理连接。本轮测试未覆盖公网 IPv6 或 QUIC。

## 🔗 相关链接

| 内容 | 入口 |
| --- | --- |
| 使用说明 | [中文官网](https://makelifeasier.github.io/Clash-Kill-Switch-SuperPower/zh/) |
| 技术对比 | [12 款同类工具的公开功能对比](https://github.com/makelifeasier/Clash-Kill-Switch-SuperPower/blob/main/README.zh-CN.md#同类项目对比) |
| 测试范围 | [v1.5.4 实测记录](https://github.com/makelifeasier/Clash-Kill-Switch-SuperPower/releases/tag/v1.5.4) |
| 下载 | [安装包与 SHA-256](https://github.com/makelifeasier/Clash-Kill-Switch-SuperPower/releases/latest) |

## 🖼️ 项目图片

![中文界面的规则保护状态与模式切换按钮，界面为模拟状态](https://raw.githubusercontent.com/makelifeasier/Clash-Kill-Switch-SuperPower/main/docs/images/protection-zh.png)

## 使用前须知

适用于 Windows 11 x64。安装器尚未签名，运行前请先核对 SHA-256。首次启动默认关闭保护。规则保护需要配套内核，严格出口保护需要服务托管和专用代理。
