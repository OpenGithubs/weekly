# 纯浏览器零联网 AI 对话与文档双向脱敏还原台: 脱敏盾 PII Shield

## 📌 项目信息

- **项目名称**：`zidliu11-ops/zidliu11-ops.github.io` (`pii-shield`)
- **项目地址**：https://github.com/zidliu11-ops/zidliu11-ops.github.io/tree/main/pii-shield
- **项目简介**：MIT 开源、单文件离线可用（`Network = 0`）的 AI 对话与文档敏感信息双向脱敏/无损还原工具，发给大模型前一键打码，收到回复毫秒还原。

## ✍️ 推荐理由

日常把合同、日志、财税或业务文本发给 DeepSeek / ChatGPT / Claude 前，手工打码很慢且容易遗漏敏感信息，收到 AI 回复后再逐个还原占位符更是折磨。

**脱敏盾 PII Shield**（18/18 单测全绿，已入选 `1c7/chinese-independent-developer` 主榜）提供零上传本地闭环：
1. **国标级校验防误杀**：内置大陆身份证 ISO 7064 校验位、银行卡 Luhn 校验、手机号、企业税号、邮箱、IPv4、常见 API Key / JWT 与自定义公司/人名黑白名单；
2. **确定性双向无损还原**：同一敏感实体确定性映射到相同占位符（如 `[手机号_01]`），粘贴 AI 回复即可一键还原，并兼容大模型偶发改写全角 `【手机号_01】`；
3. **单文件断网直用**：支持一键导出纯明文单文件 HTML，在严格管控的企业内网断网电脑中照常运行，无使用次数限制。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 演示地址 | https://zidliu11-ops.github.io/pii-shield/ |
| 工坊官网 | https://zidliu11-ops.github.io/ |
| 其他仓库 | https://github.com/zidliu11-ops/zidliu11-ops.github.io/tree/main/pii-shield |

## 💡 使用心得

打开网页免注册即可使用，F12 Network 面板可 10 秒审计验证全过程 0 请求外发；适合法务、财务、研发和经常需要把脱敏资料喂给大模型的职场人群。

## 接入或使用示例

直接访问 https://zidliu11-ops.github.io/pii-shield/ 或点击页面右上角导出单文件 HTML 离线运行。
