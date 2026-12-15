# 开源项目推荐｜BranchState

## 项目信息

- 项目名称：uniqueopensource/branchstate
- 项目地址：https://github.com/uniqueopensource/branchstate
- 项目简介：为 SQLite 和本地文件保存可验证的快照，并把快照恢复到独立的可写环境中，方便开发者试验而不覆盖原始数据。

## 推荐理由

跑数据库迁移或者测试写入操作时，复制代码分支并不会同时复制数据库。BranchState 提供本地快照、校验和独立恢复，适合在副本里试验。仓库附有 SQLite 和文件的示例，不需要云账号。

这是 UniqueOSS 维护者自荐。项目为源码开发预览，没有安装包，不建议用作生产备份。

## 相关链接

- [官方文档](https://uniqueoss.com/docs/branchstate)
- [源码构建与入门示例](https://github.com/uniqueopensource/branchstate#quick-start)
