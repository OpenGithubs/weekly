# MartLLM 插件 · 在 Claude Code 里做图片、视频和配音，先看价格再生成

## 项目信息

- **项目名称**　martllm-claude-plugin
- **项目地址**　https://github.com/AL-Global-Org/martllm-claude-plugin
- **项目简介**　Claude Code、Cowork 和 Claude 应用的 MartLLM 插件：用一个 MartLLM 账号生成图片、视频、视频广告、配音和音乐，生成之前先报价。MIT 许可。

## 推荐理由

我们是项目维护方。让编程助手去生成一段视频，最容易出问题的往往不是模型，而是请求本身：参数名写错了、时长不在模型支持的范围内、该带图片的模型没带图片。这些错误要等真正提交任务才会暴露，有时还已经扣了费。

这个插件把"报价"和"生成"拆成两步。插件里有两个 MCP 服务：

- `martllm-prices`（`https://api.martllm.com/mcp/public`）不需要账号，提供 `list_models`、`get_model`、`quote` 三个只读工具。它会检查一次请求，返回改正后的请求和这次请求的价格，什么都不生成，也不扣费。
- `martllm`（`https://api.martllm.com/mcp/connect`）在浏览器里登录后才能用，负责真正生成图片、视频和音乐、等待任务、查看余额。会花钱的工具在描述里写明，并标记为非只读。

插件还带了十个按任务划分的技能（图片、改图、视频、音乐、配音、3D、视频广告、对话、文字工具、选模型），Claude 只加载当前请求需要的那一个。

## 相关链接

| 类型 | 地址 |
| --- | --- |
| 插件说明 | [README](https://github.com/AL-Global-Org/martllm-claude-plugin/blob/main/README.md) |
| 每个工具的说明 | [plugins/martllm/README.md](https://github.com/AL-Global-Org/martllm-claude-plugin/blob/main/plugins/martllm/README.md) |
| 在线文档 | [MCP 接入](https://martllm.com/docs/mcp) |
| 更新记录 | [CHANGELOG.md](https://github.com/AL-Global-Org/martllm-claude-plugin/blob/main/CHANGELOG.md) |

## 使用心得

先报价再生成，能在花钱之前发现参数问题。比如给 `quote` 发一个 5 秒的文生视频请求，参数写成 `duration`，返回结果里会有 `corrected`，说明这个接口的时长参数叫 `duration_seconds`，并给出改好的 `corrected_request`。把它原样交给生成工具就行。返回结果里还有 `max_cost_usd`，作为请求的 `max_cost` 一起发送，这次请求的计费就不会超过它。

## 使用示例

不装插件也能先试一下无需账号的报价服务。下面两条命令只读，不需要密钥，不会扣费。

列出工具：

```sh
curl -s https://api.martllm.com/mcp/public \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

给一个 5 秒的文生视频请求报价：

```sh
curl -s https://api.martllm.com/mcp/public \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"quote","arguments":{"model":"bytedance/seedance-2-0-text-to-video","prompt":"a glass bottle on a beach, slow push-in","duration":5}}}'
```

在 Claude Code 里安装插件：

```sh
claude plugin install martllm --marketplace AL-Global-Org/martllm-claude-plugin
```

然后启动 `claude`，直接说"做一段 5 秒的视频：海滩上的一个玻璃瓶"。第一次需要账号时，Claude 会打开浏览器，按 **Connect** 登录即可。

插件使用 MIT 许可。生成内容需要 MartLLM 账号，余额预付，每次请求按生成前显示的价格计费，失败的请求不收费。
