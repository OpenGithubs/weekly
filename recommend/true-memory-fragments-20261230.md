# True Memory Fragments：在编程助手保存前，提醒它读过的代码变了

## 📌 项目信息

- **项目名称**：kyle641320/true-memory-fragments（作者自荐，MIT）
- **项目地址**：https://github.com/kyle641320/true-memory-fragments
- **项目简介**：在接入 OpenClaw 的文件工具写入前，核对编程助手读过的依赖，发现变化时暂停写入，让助手重读后决定怎么改。

## ✍️ 推荐理由

A 要改购物车，先读了价格函数，看到的是 12 美元。B 随后把价格单位改成美分，返回 1200。两边改的是不同文件，即使 Git 能合并，按旧单位结账仍会把金额放大 100 倍。

这个项目提供一个不需要模型或 API Key 的演示。可以观察两次暂停：第一次是依赖变了，第二次是读完新代码却仍提交同一份旧稿。脚本会核对文件是否真的没写进去，再检查修正后的结果。

这里最值得区分的是“拦住了”和“改对了”。在项目方选取的 60 组已知旧解会失效的对照任务中，40 组拦住了首次旧稿，36 组最终通过测试。这不是日常开发的成功率。插件不覆盖任意 shell 写入，单独的 MCP 检索服务也不拦写。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 中文介绍 | https://github.com/kyle641320/true-memory-fragments/blob/master/README.zh-CN.md |
| 演示 | https://github.com/kyle641320/true-memory-fragments#demo |
| 对照与失败案例 | https://github.com/kyle641320/true-memory-fragments/blob/master/docs/validation/2026-12-18-reflex.md |

## 接入或使用示例

需要 Git、Node.js 24、npm 和 Python 3.10+。在新目录运行：

```sh
git clone --depth 1 --branch v0.1.0rc17 https://github.com/kyle641320/true-memory-fragments.git
cd true-memory-fragments/integrations/reflex/openclaw-plugin
npm ci --ignore-scripts
node demo.cjs
```
