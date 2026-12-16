# 用 Moltskin Browser 检查翻译后被截断的按钮

## 📌 项目信息

| 项目 | 内容 |
| --- | --- |
| 项目名称 | yushui2022/Moltskin-Browser |
| 项目地址 | https://github.com/yushui2022/Moltskin-Browser |
| 项目简介 | 基于 Chromium 的开源指纹浏览器，可在本机保留多套独立登录环境，用桌面窗口、命令行或 MCP 检查同一网页。 |
| 许可证 | MIT |

## ✍️ 推荐理由

把「保存修改」翻译成德文后，按钮只剩下半截文字。开发者在自己的语言环境下打开页面，很容易漏掉这个问题。

Moltskin 可以为不同测试环境分别保留登录状态、语言和时区。先用两个窗口并排看页面，再让命令行或 AI 助手读取按钮的实际宽度，就能把肉眼看到的差异写成可复查的记录。对需要来回切换管理员和普通成员的开发者，这套方法也适用。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 使用说明 | [中文文档](https://github.com/yushui2022/Moltskin-Browser/blob/main/docs/i18n/README.zh-CN.md) |
| 桌面应用 | [macOS、Windows 和 Linux 测试版](https://github.com/yushui2022/Moltskin-Browser/releases) |
| 命令行工具 | [PyPI 上的 moltskin](https://pypi.org/project/moltskin/) |

## 🖼️ 项目图片

![Moltskin 桌面环境管理界面](https://raw.githubusercontent.com/yushui2022/Moltskin-Browser/main/docs/screenshots/overview.png)

## 💡 使用心得

在下面的本地示例中，英文按钮没有横向溢出，德文按钮的内容比可用宽度多了 45 像素。具体差值会随字体和系统变化。排查真实页面时，先固定窗口尺寸、缩放比例和用户权限，再切换语言。发现溢出后还要确认它是否影响理解，有些界面原本就设计了省略显示。

## 接入或使用示例

新建一个空目录，保存以下内容为 `index.html`。这里把两种语言的按钮放在同一页，方便复现。

```html
<!doctype html>
<meta charset="utf-8">
<style>
  button { font: 16px sans-serif; max-width: 136px; padding: 4px 8px;
           box-sizing: border-box; white-space: nowrap; overflow: hidden;
           text-overflow: ellipsis; }
</style>
<button lang="en">Save changes</button>
<button lang="de">Änderungen speichern</button>
```

在该目录运行 `python3 -m http.server 8080 --bind 127.0.0.1`。启动 Moltskin 桌面应用，在另一个终端运行下面的命令。示例使用 Python 3.11 或更高版本和 `moltskin` 1.0.4 提供的 CLI。请把 `locale-qa` 换成已有测试环境的准确名称，避免误建新环境。

```bash
moltskin-browser run --profile "locale-qa" <<'PYTHON'
open_or_reuse_tab("http://127.0.0.1:8080/")
wait_for("button[lang=de]", timeout=8)
log(js("""[...document.querySelectorAll("button[lang]")].map(b => ({
  lang: b.lang,
  width: b.clientWidth,
  overflow: Math.max(0, b.scrollWidth - b.clientWidth)
}))""")["result"])
PYTHON
```

`width` 是按钮的可用宽度，`overflow` 是超出的像素数。示例只读取本地测试页的布局信息。检查完毕后，可在启动本地服务器的终端按 Ctrl+C 停止服务。
