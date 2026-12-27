# OmegaStar：像带新同事一样，用对话培养自己的 AI 员工

## 📌 项目信息

- **项目名称**：itsfutsy/OmegaStar（作者自荐，AGPL-3.0 开源）
- **项目地址**：https://github.com/itsfutsy/OmegaStar
- **项目简介**：开源桌面应用。描述你想招什么样的 AI 员工，像带新同事一样和它对话，它就能用你自己的 Claude Code 或 Codex 完成工作。
- **项目图片**：https://raw.githubusercontent.com/itsfutsy/OmegaStar/master/.github/assets/banner.png

## ✍️ 推荐理由

很多人想让 AI 替自己处理日常工作，却卡在智能体循环、工具调用和各种集成上。OmegaStar 换了一个思路：先想清楚要招什么样的员工，再通过对话教它做事。

- **直接用你已有的环境**：它不另造运行时，员工默认通过你电脑上已登录的 Claude Code 工作，也可以改用 Codex。
- **教过的内容会留下来**：你在对话里纠正它，它会把做法写进 Skills。每次修改都有版本记录，可以撤销。
- **真实同事也在组织架构图上**：员工知道什么时候该找人、找谁、怎么联系。
- **由你把关**：新员工默认受监督，被拦截的操作会在收件箱里等你批准。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/itsfutsy/OmegaStar#readme |
| 视频介绍 | https://github.com/user-attachments/assets/db3e331b-af9e-4dea-aa12-97bc4a2c65b1 |

## 🖼️ 项目图片

![OmegaStar 组织架构图](https://github.com/user-attachments/assets/519ea3ad-551c-4049-8704-a33ff6f49d56)

## 💡 使用心得

- 先说限制：首次设置前必须先安装并登录 Claude Code，用量和费用以你自己的套餐为准。
- 目前是 Alpha 版，只有英文界面。
- 员工以你的登录身份运行，没有沙箱隔离，建议先保持默认的受监督模式。
- 电脑需要保持唤醒，计划任务才会执行。
- 桌面应用免费，可选的手机应用需要付费订阅。

## 接入或使用示例

1. 安装 Claude Code 并登录，运行 `claude auth status` 确认 `loggedIn: true`。
2. 从 https://github.com/itsfutsy/OmegaStar/releases/latest 下载 macOS、Windows 或 Linux 安装包。
3. 打开 OmegaStar 完成初始设置，选一个模板招聘第一位员工，然后交给它一项任务。
