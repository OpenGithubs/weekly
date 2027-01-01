# 零依赖多连接下载引擎：via54Download

## 📌 项目信息

- **项目名称**：veawho/via54Download
- **项目地址**：https://github.com/veawho/via54Download
- **项目简介**：纯 Python 标准库实现的多连接下载引擎，桌面 GUI 之外同时提供 CLI、HTTP REST 与 MCP 控制面，支持断点续传、多源镜像聚合、BitTorrent / Magnet 与 eD2K 链接。
- **项目图片**：https://raw.githubusercontent.com/veawho/via54Download/main/assets/via54-icon-128.png

## ✍️ 推荐理由

大文件下载平时多交给 IDM、aria2 或浏览器插件，但这些工具要接进自动化流程、或者交给 agent 调用时，通常还得在外面额外包一层。via54Download 的做法是把下载引擎本身做成可编程的：同一个包既是带窗口的常规下载器（任务列表、进度、暂停/继续/删除、剪贴板监听），也能以 CLI、HTTP REST 服务和 MCP stdio 服务的形式跑起来。

几个值得关注的实现点：

- **零第三方依赖**。只依赖 Python 标准库（3.9+），不需要 `requests`、`aiohttp`，也不依赖外部的 aria2 进程。装完就是自包含的下载器，对受限网络和离线部署环境比较友好。
- **多连接分段 + 断点续传**。走 HTTP Range 分段下载，用分片位图记录已完成块，中断后从断点继续，而不是整个文件重下。
- **自适应并发（AIMD）**。按实测吞吐增益爬坡加连接，遇到 429/503 乘性退避，并按 host 记住安全上限，避免把站点限流打成失败。
- **多源镜像聚合**。同一文件可以配多个 URL 并行取片，带源级权重与失败冷却；也支持 Metalink（`.meta4` / `.metalink`）多镜像聚合，并自动核对官方校验和。
- **协议不只 HTTP**。除 HTTP/HTTPS 外支持 BitTorrent / Magnet（tracker、显式 peer、ut_metadata 元数据交换）和 eD2K / eDonkey 链接，均为块级断点续传。
- **为 agent 准备的控制面**。REST 接口带 Token 鉴权，MCP 提供 9 个工具，进度通过 SSE（`text/event-stream`）推送，调用方不需要轮询。另有 MV3 浏览器扩展，把浏览器下载直接交给引擎，并自动携带 Cookie / Referer / UA。

项目已发布到 PyPI（`via54download` 2.4.7）与官方 MCP Registry（`io.github.veawho/via54download`），许可证为 MIT。对于需要把下载能力嵌进脚本、流水线或多 agent 工具的开发者，这是一个可以直接调用、也可以拆开改的实现参考。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://via54.net/index/tool-via54download.html |
| 官方博客 | https://via54.net/index/blog/via54download-larkgroups-vs-idm-aria2-cloud-sync.html |
| 演示地址 | https://via54.net/mcp |
| 视频介绍 | — |
| 相关讨论 | https://github.com/veawho/via54Download/issues |
| 其他仓库 | https://github.com/veawho/via54Download |

## 🖼️ 项目图片

![via54Download](https://raw.githubusercontent.com/veawho/via54Download/main/assets/via54-icon-128.png)

## 💡 使用心得

如果只是偶尔下几个文件，GUI 版（`via54dl-gui`）够用，任务表格里能直接看到速度、剩余时间和当前连接数。真正省事的是把它当服务跑：`via54dl serve` 起 REST 或 `via54dl mcp -d ./downloads` 起 MCP，之后无论是写脚本还是让 agent 调度，都不必再解析进度条。

几个实际踩过的点：

- MCP 的 `--dir` 一定用绝对路径，文件只会写进这个目录，用相对路径容易找不到落盘位置。
- 同一文件配多个镜像 URL 时，速度提升比单纯加连接数更明显，但源质量差别大，权重不要平均给。
- 国内 PyPI 镜像有时同步慢，装 2.4.7 如果提示找不到版本，加 `--index-url https://pypi.org/simple/` 走官方源即可。
- 站点限流严格的场景，把并发上限压低比让 AIMD 去试探更稳。

## 接入或使用示例

### 安装

```bash
pip install via54download
```

装完得到两个命令：`via54dl`（CLI，含 `download` / `handoff` / `probe` / `serve` / `mcp` / `bench` / `gui` 子命令）与 `via54dl-gui`（桌面 GUI，Windows 下不弹控制台窗口）。

不想装进全局环境，可以用 uv 直接跑：

```bash
uvx --from via54download via54dl mcp -d ./downloads
```

### 命令行下载

```bash
# 多连接分段下载（HTTP / 磁力 / 种子 / eD2K 同一入口）
via54dl download https://example.com/big.iso -d ./downloads

# 浏览器接管入口：把浏览器侧请求交给引擎，可显式带 Cookie / Referer / UA
via54dl handoff https://example.com/a.zip --cookie "S=xxx" --referer https://site/
```

### 接入 MCP 客户端

```bash
# Claude Code（--dir 必须是绝对路径）
claude mcp add via54download -- via54dl mcp --dir /absolute/Downloads
```

其他 MCP 客户端按 stdio 方式配置同样的命令即可，服务暴露 9 个工具。需要注意其中 5 个会改变任务状态或写盘（`download` / `handoff_download` / `pause_download` / `resume_download` / `cancel_download`），`cancel_download` 带 `delete_file=true` 时会删掉已下载分片且不可恢复。

### 调用 REST 控制面

```bash
via54dl serve --port 8770 --token mytoken -d ./downloads
```

```bash
curl -H "X-API-Token: mytoken" "http://127.0.0.1:8770/v1/downloads"
```

鉴权用 `X-API-Token` 头或 `?token=` 查询参数，`/health` 与 `/openapi.json` 免鉴权。单任务与全局进度都可以订阅 SSE 流获取，无需轮询。更多参数见 [README](https://github.com/veawho/via54Download#readme)。
