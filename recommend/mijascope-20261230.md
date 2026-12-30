# 项目短标题:MijaScope 下载约 18 MB 的自托管 SQL 看板

## 📌 项目信息

- **项目名称**：XJOC/mijhar
- **项目地址**：https://github.com/XJOC/mijhar
- **项目简介**：开源（MIT）的自托管 SQL 查询与看板工具，一个 Rust 可执行文件，支持读取 MySQL、MariaDB、PostgreSQL、SQLite。
- **项目图片**：https://raw.githubusercontent.com/XJOC/mijhar/main/docs/assets/dashboard-light.png

## ✍️ 推荐理由

我们是这个项目的开发者，算是自荐。

不少团队只需要一个能写 SQL、看图表的内部页面，看板工具本身却比预想的重。MijaScope 就是为内存不多的服务器做的：React 界面编译进同一个可执行文件，设置存在一个 SQLite 文件里，对业务数据库只做读取。

我们在全新的 Ubuntu 24.04 机器上做了对比，接入数据之前、默认配置、各跑 5 次取中位数：

| | MijaScope v2.20.2 | Metabase v0.66.3.5 | Redash 26.9.0 |
| --- | ---: | ---: | ---: |
| 下载大小 | 17.7 MB | 867 MB | 781 MB |
| 空载内存（16 GB 机器） | 16.6 MB | 1,932 MB | 3,068 MB |
| 限 1 核 1 GB 时首次启动 | 0.20 秒 | 5 次均未启动 | 5 次均未启动 |

完整对比（英文，含 Grafana 和 Superset；1 GB 下 Grafana 正常启动，Superset 能启动，但有进程被系统杀掉）：https://github.com/XJOC/mijhar/blob/main/docs/dashboard-tools-compared.md

还做不到的事：可视化查询构建器目前只支持 MySQL 和 MariaDB；简体中文界面是机器翻译，尚未校对。如果需要连很多种数据库，Metabase 仍然更合适。项目 2026 年 12 月才发布第一个版本。

说明：项目开发借助了 AI 工具，本文中文由 AI 协助撰写。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 安装文档（英文） | https://github.com/XJOC/mijhar/blob/main/docs/deploy/install.md |
| 演示地址（免注册，托管在 Cloudflare Pages，国内可能需要代理） | https://mijascope.pages.dev/demo/ |

## 🖼️ 项目图片

![MijaScope 销售看板（示例数据）](https://raw.githubusercontent.com/XJOC/mijhar/main/docs/assets/dashboard-light.png)

## 接入或使用示例

```bash
docker run -d --name mijhar --restart unless-stopped -p 127.0.0.1:8080:8080 -v mijhar-data:/var/lib/mijhar ghcr.io/xjoc/mijhar:v2.20.2
```

打开 http://localhost:8080 创建管理员账号，添加数据库后就可以写第一条 SQL，保存为问题，再放进看板。镜像和界面里目前仍使用 Mijhar 这个名字。
