# BatteryHub 在 Windows 托盘里看无线外设电量

## 📌 项目信息

- **项目名称**　BigTiger12688/BatteryHub
- **项目地址**　https://github.com/BigTiger12688/BatteryHub
- **项目简介**　在 Windows 托盘里一起查看蓝牙和兼容的 2.4 GHz 外设电量，按设备设置低电量提醒。
- **项目图片**　[界面预览](https://raw.githubusercontent.com/BigTiger12688/BatteryHub/main/docs/social.png)

## ✍️ 推荐理由

一套领夹麦克风，两只发射器共用一个接收器。录音前如果只看到一个电量数字，很难知道哪一只该充电。BatteryHub 可以把支持的发射器分开显示。假设一只是 96%，另一只只剩 18%，托盘会优先显示 18%。点开后就能看到该给哪一只充电。

我用 Rust 和 Tauri 2 重写了这款工具。它能同时读取蓝牙设备和部分 USB 接收器上报的电量。设备离线或读数过期后，旧数据不会继续触发低电量提醒。还没接好外设时，也可以用命令行的演示模式先看数据结构。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 中文文档 | [安装、设备兼容与命令行用法](https://github.com/BigTiger12688/BatteryHub/blob/main/README.zh-CN.md) |
| 项目主页 | [BatteryHub](https://bigtiger12688.github.io/BatteryHub/) |
| 版本下载 | [Windows x64 安装包和便携版](https://github.com/BigTiger12688/BatteryHub/releases/latest) |
| 原项目 | [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) |

## 🖼️ 项目图片

![BatteryHub 无线外设电量界面](https://raw.githubusercontent.com/BigTiger12688/BatteryHub/main/docs/social.png)

## 接入或使用示例

下载并解压便携版，在程序目录打开 PowerShell，运行下面的命令即可查看模拟设备的 JSON 输出。

```powershell
.\BatteryHub.exe --demo --json
```

实际能否读到电量取决于设备型号、固件和连接方式。
