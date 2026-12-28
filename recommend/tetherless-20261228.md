# 连安卓热点时，让电脑用手机自己的流量：Tetherless

## 📌 项目信息

- **项目名称**：seeeeeeong/tetherless（作者自荐）
- **项目地址**：https://github.com/seeeeeeong/tetherless
- **项目简介**：电脑连上安卓手机的热点后，所有流量都经过手机上的应用上网，手机会把它记成应用流量，而不是热点流量。不需要 root。
- **项目图片**：https://raw.githubusercontent.com/seeeeeeong/tetherless/main/docs/images/overview.png

## ✍️ 推荐理由

我是韩国的开发者，中文是 Claude 帮忙翻译的。

我的套餐热点额度很少，用完以后电脑就完全断网，所以做了这个。

手机端是一个 SOCKS5 代理应用（Kotlin），电脑端用 sing-box 的 TUN 把全部流量送过去，TCP 和 UDP 都可以。电脑上设置一次，以后打开应用、连上热点就能用。应用停了的话电脑会断网，不会偷偷改用热点流量。

第一版比普通热点慢好几倍，后来发现是 TUN 的 MTU 设成了 65535，改成 1500 以后就正常了。过程写在设计文档里。

不足的地方：只支持 IPv4，不支持 iPhone。Windows 版是测试版，还没有人在真实的笔记本上试过。运营商怎么计费不一定，也可能不符合运营商的条款，请先少量试用。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 设计文档（英文） | https://github.com/seeeeeeong/tetherless/blob/main/docs/how-it-works.md |
| 下载 | https://github.com/seeeeeeong/tetherless/releases |

## 🖼️ 项目图片

![在手机上打开应用后，Mac 菜单栏面板自动切换](https://raw.githubusercontent.com/seeeeeeong/tetherless/main/docs/images/demo.gif)
