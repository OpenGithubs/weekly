# 项目短标题:多策略组合回测工具 PhotonTest

## 📌 项目信息

- **项目名称**：photon-research/photontest
- **项目地址**：https://github.com/photon-research/photontest
- **项目简介**：开源组合回测工具，多个交易策略在同一个账户里运行，共用资金、交易成本和持仓限制。
- **项目图片**：https://photonresearch.dev/logo-192.png

## ✍️ 推荐理由

我是项目作者，这是自荐。单独回测一个策略，往往看不出几个策略放在一起会怎样，因为它们会同时要用同一笔钱。PhotonTest 把多个策略和多个标的放进同一个账户，按日线或日内数据回测，并计入交易成本、借款利息和持仓限制。

规则可以用 Python 写，也可以用 RealTest 风格的脚本；直接读取未来价格的规则会被拒绝。计算核心用 Rust 编写，标普 500（约 850 只股票）20 年日线回测，在笔记本电脑上大约 5 秒。项目自带本地浏览器界面 PhotonDesk、命令行和 MCP 服务，支持 Windows、macOS 和 Linux。

回测工具采用 MIT 协议，免费使用；实盘交易是单独的付费组件，不在这个仓库里。界面和文档目前是英文。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/photon-research/photontest/blob/main/docs/CURRENT_DOCUMENT_MAP.md |
| 官方博客 | https://photonresearch.substack.com |
| 演示地址 | https://colab.research.google.com/github/photon-research/photontest/blob/main/examples/notebooks/photontest_quickstart.ipynb |
| 其他仓库 | https://github.com/photon-research/photondata |

## 🖼️ 项目图片

![PhotonDesk 运行示例组合](https://raw.githubusercontent.com/photon-research/photontest/main/docs/assets/photondesk_flagship_book.png)

##  接入或使用示例

Linux 和 macOS：

```bash
curl -LsSf https://raw.githubusercontent.com/photon-research/photontest/main/install.sh | sh
photontest quickstart
```

第二条命令会下载九只 ETF 的免费日线，运行一个由五条规则组成的示例组合，并生成 HTML 报告。Windows 的安装命令见 README。
