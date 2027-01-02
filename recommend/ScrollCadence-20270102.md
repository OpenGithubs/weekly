# 项目短标题:ScrollCadence — 用 Swift 6 诊断 macOS AppKit 60 Hz / 120 Hz 滚动事件节拍与回调抖动

## 📌 项目信息

- **项目名称**：ScrollCadence
- **项目地址**：https://github.com/coderpan/ScrollCadence
- **项目简介**：纯 Swift 6（MIT 协议）诊断包，对比 macOS AppKit `NSEvent.timestamp` 与回调到达时间，量化 60 Hz / 120 Hz 触控板滚动节拍与抖动。
- **项目图片**：https://finedot.app/og-card-zh.png

## ✍️ 推荐理由

在开发 macOS 120 Hz ProMotion 应用、自绘滚动视图或远程桌面客户端时，开发者经常遇到「FPS 看起来很高，但触控板滚屏依然发涩、掉节拍」的问题。这类问题很难靠肉眼判断根因究竟出在系统事件时间戳间隔、主线程回调堆积，还是渲染链路抖动。

`ScrollCadence` 是一个零外部依赖的纯 Swift 6 诊断包（已收录于 Swift Package Index），专门用于把滚动手感拆解成可复现的时间序列数据：

- **双时间轴对比**：同时采集 AppKit `NSEvent.timestamp` 间隔与处理回调实际到达时间，直接区分「系统源头节拍变化」与「应用主线程处理抖动」。
- **120 Hz / 60 Hz 工程实践提炼**：从真实 Mac-to-Mac 远程桌面 [FineDot](https://finedot.app/) 的高刷滚动调优中抽离并独立 MIT 开源，可直接嵌入任何 macOS AppKit 项目。
- **轻量化接入**：通过 Swift Package Manager 即可引入，不绑定特定渲染引擎，适合排查编辑器、终端、远程桌面或大列表滚动卡顿。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| Swift Package Index | https://swiftpackageindex.com/coderpan/ScrollCadence |
| 技术实践长文（DEV.to） | https://dev.to/pin_pong/why-120-hz-scrolling-still-stuttered-and-text-blurred-when-building-a-mac-to-mac-remote-desktop-ig6 |
| Swift Forums 讨论 | https://forums.swift.org/t/scrollcadence-comparing-appkit-scroll-event-timestamps-with-handler-timing/92119 |
| 关联实践项目 | https://finedot.app/ |

## 💡 使用心得

适合正在做 macOS 120 Hz 顺滑滚动优化、AppKit 自定义输入事件处理或高帧率自绘界面的独立开发者与客户端工程师。把滚动事件时间戳差值和实际处理延迟同时打点之后，很多原本「玄学卡顿」的问题几分钟内就能定位到是事件合并、主线程阻塞还是定时器对齐问题。
