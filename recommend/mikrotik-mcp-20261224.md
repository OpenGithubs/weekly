# VPN 恢复以后，回看故障前的两分钟：MikroTik MCP

## 📌 项目信息

- **项目名称**：mikrotik-mcp/mikrotik-mcp
- **项目地址**：https://github.com/mikrotik-mcp/mikrotik-mcp
- **项目简介**：用 MCP 客户端检查 RouterOS 的 VPN 状态，保存设备依赖关系，回看网络故障前后的采样记录。
- **项目图片**：https://raw.githubusercontent.com/mikrotik-mcp/mikrotik-mcp/7.18.0/docs/public/films/overview.jpg

## ✍️ 推荐理由

我是项目维护者。值班时最难查的，往往是接到电话时就已经恢复的故障。

假设仓库的同事说，刚才连不上总部。你打开终端，WireGuard 又有握手了。要判断该查哪台设备、现在的流量和刚才的异常分别是什么情况，可以把这三个问题分开。

1. **找设备。** 如果事先把仓库、网关和线路的关系存进了 Memory，新会话里也可以找回这些记录。线路有过迁移的话，先核对记录日期。
2. **看现在。** 用 `get_wireguard_status` 对比测试请求前后同一对端的收发计数。对于 OpenVPN，可以用 `list_ovpn_sessions` 看当前会话持续了多久。
3. **查之前。** 如果提前开了 Network Flight Recorder，可以回看 WAN 接口状态、CPU 和管理连接采样。发现异常时，`freeze_network_incident` 会保留已有的滚动记录，并在采集继续运行时再收集两分钟的样本。

管理连接超时，可能只是采集端连不上路由器。采样间隔内的短暂中断也可能没有留下记录。判断是否真的影响了业务，还要对照应用日志。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | [Network Flight Recorder](https://mikrotik-mcp.usestrict.dev/docs/guides/flight-recorder) |
| 视频介绍 | [Memory 如何处理两次同时修改](https://github.com/mikrotik-mcp/mikrotik-mcp/blob/7.18.0/docs/public/films/memory.mp4) |

## 🖼️ 项目图片

![Memory 拒绝过期编辑的实验记录](https://raw.githubusercontent.com/mikrotik-mcp/mikrotik-mcp/7.18.0/docs/public/films/memory.jpg)

## 接入或使用示例

项目采用 MIT 协议，用 TypeScript 和 Bun 开发。7.18.0 版有 1,368 个工具。可以先用 `find_tools` 搜索需要的能力。以下是给 MCP 客户端的一条示例指令，假设已配置名为 edge-a 的测试路由器。

> 只读检查 edge-a 上的 WireGuard。列出各个 peer 的最近握手时间和流量计数，分别标出哪些来自当前查询，哪些来自历史记录。如果当时没有开启采集，请直接说明缺少数据。
