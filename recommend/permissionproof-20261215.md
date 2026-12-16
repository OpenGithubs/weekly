# 权限规则一致性检查：PermissionProof

## 📌 项目信息

- **项目名称**：PermissionProof
- **项目地址**：https://github.com/uniqueopensource/permissionproof
- **项目简介**：检查前端、API 和数据库对同一权限规则的处理是否一致，并生成可审查的测试证据。

## ✍️ 推荐理由

我是 UniqueOSS 的维护者，这是项目自荐。应用的界面、接口与数据层往往分别实现权限判断。PermissionProof 适合团队在开发和测试时把这些规则整理到一起，查看哪些检查通过、哪些还缺少证据。可以从一条普通用户只能读取自己记录的规则开始，按文档逐层验证预期结果。

目前为开发预览，适合在测试项目中试用；不是权限执行引擎，也不能替代生产环境的权限审查。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 使用文档 | https://uniqueoss.com/docs/permissionproof |
| 源代码 | https://github.com/uniqueopensource/permissionproof |
