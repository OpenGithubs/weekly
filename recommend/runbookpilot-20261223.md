# RunbookPilot：AI 值班助手可以查日志，改线上要人签字

## 📌 项目信息

- **项目名称**　yuzhang-zhong/RunbookPilot
- **项目地址**　https://github.com/yuzhang-zhong/RunbookPilot
- **项目简介**　一个 AI 值班排障的沙箱：模型只能用只读的 MCP 工具查指标、日志和发布记录，提出回滚或重启金丝雀后，要操作员签字批准才会执行，执行完再单独做一次健康检查。
- **项目图片**　https://raw.githubusercontent.com/yuzhang-zhong/RunbookPilot/main/docs/console-hero.jpg

## ✍️ 推荐理由

我是作者。做这个是因为日志本身就是不可信输入，一行被人塞进去的日志就可能骗模型去回滚错的服务。

所以 RunbookPilot 把「查」和「改」分开：模型没有 shell 和集群权限，日志只当数据看；能提的修复只有 `rollback_release` 和 `restart_canary` 两种，由普通代码按白名单检查后签一个 5 分钟有效、绑定参数的 HMAC 令牌，人点批准才会执行。

网页演示是固定数据，不调 Qwen、不连集群，也不校验令牌；想看真实的策略检查和签名校验要本地起 API。MIT。

## 🔗 相关链接

| 内容 | 链接 |
|---|---|
| 网页演示 | https://yuzhang-zhong.github.io/runbookpilot/ |
| 演示视频 | https://youtu.be/4Qg4nUWINgc |
| 架构说明 | https://github.com/yuzhang-zhong/RunbookPilot/blob/main/docs/architecture.md |
