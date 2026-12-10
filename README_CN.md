# KER Manager

[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)](https://github.com/openarmx/openarmx_ker_manager/releases/latest)
[![Ubuntu 22.04](https://img.shields.io/badge/Ubuntu-22.04%20amd64-E95420?logo=ubuntu&logoColor=white)](https://github.com/openarmx/openarmx_ker_manager/releases/latest)
[![Version](https://img.shields.io/badge/version-1.0.0-6750A4)](https://github.com/openarmx/openarmx_ker_manager/releases)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE.txt)

[English](README.md) | 简体中文

KER Manager 是面向 OpenArmX KER 双臂主手的桌面配置、标定、诊断和固件烧录软件。软件提供中英文 Material Design 界面，并通过 KER M5 控制器的 USB CDC 管理串口与设备通信。

> 📦 本仓库用于发布可直接使用的桌面软件。KER 固件及 ROS 2 遥操作源码由下方列出的相关仓库维护。

## ✨ 功能特性

- 📶 扫描 WiFi 网络、保存或清除凭据，并可在不重启设备的情况下切换 KER 的 USB/WiFi 数据传输方式。
- 🎯 查看 16 路编码器的处理角度、原始角度和通信错误，并对全部或选中的关节执行标定。
- 🖥️ 在同一界面查看 M5 固件、IP 地址、RSSI、传输方式和 TCP 客户端状态。
- 🔌 自动发现常见的 M5、UPDI 烧录器和 USB 串口设备。
- 🧰 通过 USB CDC 连接查看设备响应、读取传感器数据并重启 M5。
- 🔥 使用内置或自选的 Encoder HEX、M5 合并 BIN 固件进行烧录。
- 🧪 扫描 Encoder ID 1–16，并持续监视已检测编码器的角度。
- ⬆️ 从 GitHub 或 Gitee 检查、下载、校验并安装最新的 KER 官方固件 Release。
- 🌐 界面支持简体中文和英文切换，并提供浅色与深色主题。

## 💻 支持的系统

| 操作系统 | 架构 | 安装包 |
|---|---|---|
| Windows 10 或 Windows 11 | 64 位（x64） | Windows 安装程序（`.exe`） |
| Ubuntu 22.04 LTS | amd64 / x86-64 | Debian 软件包（`.deb`） |

> ℹ️ 当前 Release 不支持 32 位 x86、Windows ARM64 或 Ubuntu ARM64。

## 📥 下载与安装

请从 [Releases 页面](https://github.com/openarmx/openarmx_ker_manager/releases/latest)下载最新的软件包。

### Windows 10/11

1. 从最新 Release 下载 Windows `.exe` 安装程序。
2. 运行安装程序并按照安装向导完成操作。
3. 从开始菜单或可选的桌面快捷方式启动 **KER Manager**。

对于刚发布的应用，Windows 可能会显示 Microsoft Defender SmartScreen 提示。请先确认安装包来自本仓库的官方 Releases 页面，再选择 **更多信息 → 仍要运行**。

### Ubuntu 22.04

下载 `amd64.deb` 软件包并执行：

```bash
sudo dpkg -i ker-manager_*_amd64.deb
```

从应用程序菜单打开 **KER Manager**，或执行：

```bash
ker-manager
```

Debian 软件包会安装所需的 USB/串口 udev 规则。如果安装时 KER 或烧录器已连接，请在安装后拔下并重新连接设备。

## 🔗 OpenArmX KER 生态

- 🧩 [KER 固件](https://github.com/openarmx/openarmx_firmware_ker) — M5Stack CoreS3-SE 与 ATtiny1616 编码器固件。
- 🤖 [KER ROS 2 遥操作](https://github.com/openarmx/openarmx_teleop_ker) — 面向 Ubuntu 22.04 / ROS 2 Humble 的 USB/WiFi 驱动、安全 bridge、launch 文件和 RViz2 面板。
- 📖 [OpenArmX 在线文档](http://docs.openarmx.com/) — 产品手册与平台文档。
- 🌐 [OpenArmX 官方网站](https://openarmx.com/) — 产品和公司信息。

KER Manager `1.0.0` 内置 KER M5 固件 `v3.3.0`。当官方发布更新的正式固件时，可通过**更新固件**功能获取。

## 🛠️ 故障排查

### 未显示串口

- 使用支持数据传输的 USB 线，不要使用仅供充电的线缆。
- 重新连接设备、刷新串口列表，并尝试其他 USB 接口。
- 关闭可能已占用串口的串口监视器、烧录工具或其他软件。
- 在 Windows 设备管理器中检查 M5 或 USB 串口设备及其驱动状态。
- 在 Ubuntu 安装 `.deb` 后拔下并重新连接设备；如仍无权限，请注销后重新登录，使更新后的设备权限生效。

### 未检测到 M5 烧录模式

让 M5 进入下载模式，重新连接设备并刷新串口列表。不同控制器版本的按键操作可能不同，请参阅 KER 硬件文档。

### WiFi 无法连接

- 确认 SSID 和密码正确，并确保存在 2.4 GHz 网络。
- 确保 KER 与主机位于同一局域网。
- M5 同时只接受一个 WiFi TCP 客户端；连接新客户端前，请停止已有的 ROS driver 或测试客户端。
- 如果无法解析 `openarm-ker.local`，请使用 KER Manager 或 M5 屏幕显示的 IP 地址。

### 固件更新失败

检查网络连接，并尝试切换 GitHub/Gitee 下载源。KER Manager 会在替换本地固件前校验下载压缩包及其校验和，因此更新失败不会破坏当前已有固件。

## 📄 许可证

本项目采用[知识共享署名-非商业性使用-相同方式共享 4.0 国际许可证](LICENSE.txt)（CC BY-NC-SA 4.0）。

版权所有 © 2026 成都长数机器人有限公司（Chengdu Changshu Robot Co., Ltd.）

本软件按“原样”提供，不附带任何形式的保证。发行软件中包含的第三方组件仍分别遵循其各自的许可证。

## 📬 联系我们

### FOXTECH

| 联系方式 | 信息 |
|---------|------|
| 📧 邮箱 | support1@foxtechrobot.com |
| 📱 电话 / WhatsApp | +86 186 9812 6104 |
| 📍 地址 | 天津市西青区・国家级自主创新示范区（华苑科技园） |
| 👤 联系人 | 张女士 |
| 🛒 获取 | [购买](https://store.foxtech.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [了解更多](https://www.foxtechrobotics.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton-for-robot-teleoperation-open-source-development-imitation-learning-data-collection.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
