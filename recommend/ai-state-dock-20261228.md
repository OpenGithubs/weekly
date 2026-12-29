# 谁在等我点确认？把编程助手放进同一间小屋的栖光工作室

## 📌 项目信息

- **项目名称**　ai-state-dock（栖光工作室）
- **项目地址**　https://github.com/51909058-cpu/ai-state-dock
- **项目简介**　Windows 桌宠，把 Codex、Claude Code、Gemini CLI 等工具的本机状态放进一间 2.5D 小屋，最多同时显示四位住客，还能通过 Wi-Fi 把画面投到 ESP32-P4 触屏。

## ✍️ 推荐理由

作者自荐。开着几个终端去改别的文件，等回来才发现，有一个任务早就在等我点确认了。于是我给每个工具安排了一个座位。还在工作的住客会敲键盘，等你回复的那位会举起气泡。看到提醒后，回原工具查看内容、决定是否继续。

有个细节值得一试。一个进程只上报了一次“忙碌”就退出了，桌宠要一直敲键盘吗？栖光的通用事件桥给不同状态设置了不同的有效期。最后一条 `busy` 超过 30 秒就暂时回到空闲，一条 `waiting` 则保留 30 分钟。这样一来，意外退出的任务很快会停下动作，去倒杯水回来仍能看见等待提醒。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 免安装试玩 | [点出正在等待的住客](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#waiting) |
| 触屏实拍 | [10 秒看早期 ESP32-P4 原型的触摸反馈](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#hardware) · [逛十间单人间](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#home-kimi) |
| 实现与接入 | [事件过期逻辑](https://github.com/51909058-cpu/ai-state-dock/blob/main/state_sources/_agent_events.py) · [本机接入说明](https://github.com/51909058-cpu/ai-state-dock/blob/main/docs/adapters.md) |
| 硬件 | [ESP32-P4 投屏和触摸回传](https://github.com/51909058-cpu/ai-state-dock/blob/main/firmware/hwayeh-p4-smoke/STUDIO-CONTROLS.md) |

## 🖼️ 项目图片

[![四位 AI 住客的模拟画面，其中一位在等确认](https://raw.githubusercontent.com/51909058-cpu/ai-state-dock/main/showcase/media/waiting.jpg)](https://51909058-cpu.github.io/ai-state-dock/?lang=zh#waiting)

网页版使用模拟事件，无需登录或 API Key。视频中的触屏实拍来自早期原型。电脑负责绘制，单片机负责外接屏显示和触摸回传。最新固件尚未在这套实物上复测。

原创代码采用 MIT。角色改编自 CrossPet（lokicorvus 及贡献者）、上善无形、ZipZipPipe 等社区创作，调整了动作、造型与场景。相关衍生画面按 CC BY-NC-SA 4.0 分享，详见[素材署名和许可](https://github.com/51909058-cpu/ai-state-dock/blob/main/THIRD_PARTY.md)。

## 接入或使用示例

下载源码后，把下面的示例存为项目根目录下的 `try_status.py`，用 Python 3.11 或更高版本执行 `python -B try_status.py`。用同一时刻开始的两条模拟事件，把读取时间调到一分钟后，无需实际等待。

```python
import json
from pathlib import Path
from tempfile import TemporaryDirectory
from state_sources._agent_events import read_event_state

now = 1_800_000_000_000
with TemporaryDirectory() as folder:
    event = Path(folder) / "hooks.json"
    for state in ("busy", "waiting"):
        record = {"source": "hooks", "state": state, "observed_at": now}
        event.write_text(json.dumps(record), encoding="utf-8")
        print(state, "->", read_event_state(event, "hooks", now_ms=now + 60_000))
```

输出是 `busy -> idle` 和 `waiting -> waiting`。例子用临时文件分别测试两种情况，不会读取实际会话或向模型发送请求。真实接入时，通用桥共用一个事件文件，后一次上报会覆盖前一次。要同时观察不同工具，请使用各自的状态源。
