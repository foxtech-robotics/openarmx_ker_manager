# KER Manager

[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)](https://github.com/openarmx/openarmx_ker_manager/releases/latest)
[![Ubuntu 22.04](https://img.shields.io/badge/Ubuntu-22.04%20amd64-E95420?logo=ubuntu&logoColor=white)](https://github.com/openarmx/openarmx_ker_manager/releases/latest)
[![Version](https://img.shields.io/badge/version-1.0.0-6750A4)](https://github.com/openarmx/openarmx_ker_manager/releases)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](LICENSE.txt)

English | [简体中文](README_CN.md)

KER Manager is the desktop configuration, calibration, diagnostics, and firmware flashing application for the OpenArmX KER bimanual leader device. It provides a bilingual Material Design interface and communicates with the KER M5 controller through its USB CDC management port.

> 📦 This repository distributes the ready-to-use desktop application. KER firmware and ROS 2 teleoperation source code are maintained in the related repositories listed below.

## ✨ Features

- 📶 Scan for WiFi networks, save or clear credentials, and switch KER data transport between USB and WiFi without rebooting the device.
- 🎯 View processed/raw angles and communication errors for 16 encoder channels, then calibrate all or selected joints.
- 🖥️ Inspect the M5 firmware, IP address, RSSI, transport, and TCP client status from one interface.
- 🔌 Automatically discover common M5, UPDI programmer, and USB serial ports.
- 🧰 Read device responses, inspect sensor data, and restart the M5 through the USB CDC connection.
- 🔥 Flash the bundled or a custom Encoder HEX and M5 merged BIN image.
- 🧪 Scan Encoder IDs 1–16 and continuously monitor the detected encoder angles.
- ⬆️ Check, download, validate, and install the latest official KER firmware release from GitHub or Gitee.
- 🌐 Switch the interface between English and Simplified Chinese; light and dark themes are included.

## 💻 Supported Systems

| Operating system | Architecture | Package |
|---|---|---|
| Windows 10 or Windows 11 | 64-bit (x64) | Windows installer (`.exe`) |
| Ubuntu 22.04 LTS | amd64 / x86-64 | Debian package (`.deb`) |

> ℹ️ The current releases do not support 32-bit x86, ARM64 Windows, or Ubuntu ARM64.

## 📥 Download and Install

Download the newest package from the [Releases page](https://github.com/openarmx/openarmx_ker_manager/releases/latest).

### Windows 10/11

1. Download the Windows `.exe` installer from the latest release.
2. Run the installer and follow the setup wizard.
3. Launch **KER Manager** from the Start menu or the optional desktop shortcut.

Windows may show a Microsoft Defender SmartScreen prompt for a newly published application. Verify that the installer came from this repository's official Releases page before selecting **More info → Run anyway**.

### Ubuntu 22.04

Download the `amd64.deb` package and install it with:

```bash
sudo dpkg -i ker-manager_*_amd64.deb
```

Open **KER Manager** from the application menu, or run:

```bash
ker-manager
```

The Debian package installs the required USB/serial udev rules. Unplug and reconnect the KER or programmer after installation if a port was already connected.

## 🔗 OpenArmX KER Ecosystem

- 🧩 [KER firmware](https://github.com/openarmx/openarmx_firmware_ker) — M5Stack CoreS3-SE and ATtiny1616 encoder firmware.
- 🤖 [KER ROS 2 teleoperation](https://github.com/openarmx/openarmx_teleop_ker) — USB/WiFi driver, safety bridge, launch files, and RViz2 panel for Ubuntu 22.04 / ROS 2 Humble.
- 📖 [OpenArmX documentation](http://docs.openarmx.com/) — product guides and platform documentation.
- 🌐 [OpenArmX website](https://openarmx.com/) — product and company information.

KER Manager `1.0.0` bundles KER M5 firmware `v3.3.0`. The **Update Firmware** action can retrieve a newer official stable firmware release when one is available.

## 🛠️ Troubleshooting

### No serial port is shown

- Use a USB cable that supports data, not a charge-only cable.
- Reconnect the device, refresh the port list, and try another USB port.
- Close serial monitors, flashing tools, or other applications that may already own the port.
- On Windows, check Device Manager for the M5 or USB serial device and its driver status.
- On Ubuntu, unplug and reconnect the device after installing the `.deb` package. If necessary, log out and back in so updated device permissions take effect.

### M5 flashing mode is not detected

Put the M5 into download mode, reconnect it, and refresh the port list. Refer to the KER hardware documentation for the correct button sequence for your controller revision.

### WiFi does not connect

- Confirm that the SSID and password are correct and that a 2.4 GHz network is available.
- Keep the KER and host computer on the same local network.
- Only one WiFi TCP client can connect to the M5 at a time; stop an existing ROS driver or test client before connecting another one.
- Use the IP address shown in KER Manager or on the M5 display if `openarm-ker.local` cannot be resolved.

### Firmware update fails

Check the Internet connection and try the alternate GitHub/Gitee source. KER Manager validates the downloaded archive and its checksum before replacing local firmware, so a failed update leaves the existing firmware intact.

## 📄 License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](LICENSE.txt) (CC BY-NC-SA 4.0).

Copyright © 2026 Chengdu Changshu Robot Co., Ltd. (成都长数机器人有限公司)

The software is provided “as is,” without warranty of any kind. Third-party components included in the distributed application remain subject to their respective licenses.

## 📬 Contact
### FOXTECH
| Contact | Information |
|---------|------|
| 📧 Email | support1@foxtechrobot.com |
| 📱 Phone / WhatsApp | +86 186 9812 6104 |
| 📍 Address | No.1 Plant, HIGHLAND Industrial Park, No.35 Cai Zhi Road, Xuefu Industrial Zone, Xiqing District, Tianjin,China. |
| 👤 Contact Person | Anni Zhang |
| 🛒 Get it | [Buy Now](https://store.foxtech.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) ・ [Learn More](https://www.foxtechrobotics.com/exo-ker-lite-lightweight-portable-wearable-exoskeleton-for-robot-teleoperation-open-source-development-imitation-learning-data-collection.html?utm_source=github&utm_medium=foxtech-robotics&utm_campaign=agility-Robotic-Arm) |
