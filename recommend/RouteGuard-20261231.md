# 项目短标题:RouteGuard 在 Mac 菜单栏单独断开一组域名的连接

## 📌 项目信息

- **项目名称**：RouteGuard
- **项目地址**：https://github.com/Anthony-Pan/routeguard-macos
- **项目简介**：让选定域名的 HTTPS 请求走自备的 WireGuard 隧道。可以关掉一组代理连接，其他组继续使用同一条隧道。
- **项目图片**：https://anthony-pan.github.io/routeguard-macos/preview-zh.png

## ✍️ 推荐理由

假设你想测试文档服务断线后会发生什么，同时又在下载另一个站点的文件。关掉整条 VPN 会一起影响两边。RouteGuard 把开关放在本机代理上，关闭自定义组时，代理会断开这一组已有的连接并拒绝新连接，其他开启的组可以继续用。

内置 Claude、Google 和 OpenAI 两个分组，还可以导入最多 64 个自定义域名。预演网页和 Mac 客户端共用 Go 规则。试用时只需改几个开关，不需要提交 VPN 配置，也不会访问你填入的网站。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 演示地址 | [在线试分流](https://anthony-pan.github.io/routeguard-macos/?lang=zh) |
| 分组和清单格式 | [自定义分流说明](https://github.com/Anthony-Pan/routeguard-macos/blob/main/docs/自定义分流.md) |
| 离线预演与源码 | [GitHub Releases](https://github.com/Anthony-Pan/routeguard-macos/releases/latest) |

## 🖼️ 项目图片

![切换自定义分组时，预演图会显示匹配的规则和请求去向](https://anthony-pan.github.io/routeguard-macos/preview-zh.png)

## 💡 使用心得

打开预演，关掉「自定义域名」，示例 `api.docs.example.org` 会被拒绝。此时点 Claude，结果仍是走专线。再点「未列出」，切换自动和显式代理，会发现同一个域名在前者走系统网络，在后者被拒绝。

实际接入需要在 Mac 上编译程序并自备 WireGuard 配置。保护范围限于交给代理的流量，不覆盖整机，也不按进程隔离。安装后的域名清单可被本机其他进程从 PAC 读取，请避开需要保密的域名。

## 接入或使用示例

构建后就能在终端做一次离线对照，无需安装登录项或启动 VPN。下例使用预演页默认导出的清单。

```sh
./routeguard plan --domains "$HOME/Downloads/domains.routeguard.txt" --off custom api.docs.example.org chatgpt.com
```

项目自荐，MIT 开源。本次更新、测试和投稿由 Codex 在作者授权下完成。
