<div align="center">

# JourneyMap Quick Teleport - GTNH

**为 GTNH（Minecraft 1.7.10）的 JourneyMap 全屏地图添加右键快捷传送菜单**

[![Latest Release](https://img.shields.io/github/v/release/peco331/journeymap-quick-teleport-GTNH?label=Release&color=2f81f7)](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest)
[![CI](https://github.com/peco331/journeymap-quick-teleport-GTNH/actions/workflows/ci.yml/badge.svg)](https://github.com/peco331/journeymap-quick-teleport-GTNH/actions/workflows/ci.yml)
[![Secret Scan](https://github.com/peco331/journeymap-quick-teleport-GTNH/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/peco331/journeymap-quick-teleport-GTNH/actions/workflows/secret-scan.yml)
[![License: LGPL-3.0](https://img.shields.io/badge/License-LGPL--3.0-blue.svg)](LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.7.10%20%7C%20GTNH%202.9.x-orange)](#安装)

[功能](#功能) · [交互流程](#交互流程) · [安装](#安装) · [构建与测试](#构建开发者) · [更新日志](CHANGELOG.md) · [English](#english)

</div>

---

## 功能

在 JourneyMap 全屏地图（默认 `J` 键）任意位置点击鼠标右键弹出菜单：

| 菜单项 | 说明 |
| --- | --- |
| **传送到此处** | 直接执行 `/tp` 并自动关闭全屏地图，不弹出聊天输入框 |
| **新建导航点** | 打开 JourneyMap 导航点编辑器，自动填入目标坐标 |

- 菜单标题显示鼠标所指坐标；指向已有导航点时显示名称，并按该导航点高度传送。
- 按 `Esc`、点击菜单外区域或再次右键关闭菜单。
- 适配 GTNH 2.9 的 `lwjgl3ify` 与 Windows DPI 缩放，悬停坐标与地图底部显示保持一致。

> [!NOTE]
> 传送基于 `/tp` 指令，需要当前世界或服务器授予该指令权限。

---

## 交互流程

```mermaid
flowchart LR
    A["全屏地图（J）右键点击"] --> B["读取悬停方块 / 导航点坐标"]
    B --> C{"选择菜单项"}
    C -->|"传送到此处"| D["确定安全高度 Y<br/>（导航点高度 / 已加载地表 / 当前高度）"]
    D --> E["执行 /tp 并关闭地图"]
    C -->|"新建导航点"| F["打开 JourneyMap 导航点编辑器"]
```

---

## 安装

1. 前置环境：GTNH `2.9.x`（已于 `2.9.0` / `2.9.2` 实测验证；Minecraft 1.7.10），内置 `journeymap-1.7.10-5.2.23-unlimited`。
2. 从 [Releases](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest) 下载 `journeymap-quick-teleport-GTNH-<版本>.jar`。
3. 放入客户端 `mods/` 目录后重启游戏。

仅需客户端安装，不修改 JourneyMap 原版 JAR；卸载时直接移除该 JAR。

---

## 构建（开发者）

复制 `paths.example.json` 为 `paths.local.json` 并填入本机 JDK、服务端、启动器库与客户端目录（也可通过环境变量 `JMQTP_JDK`、`JMQTP_SERVER_ROOT`、`JMQTP_LIBRARY_ROOT`、`JMQTP_CLIENT_ROOT` 指定），随后执行：

```powershell
.\build.ps1
py -3 .\tests\run_tests.py
```

---

## 许可证

以 [LGPL-3.0](LICENSE) 发布。本模组在运行时接入 JourneyMap，不包含其源代码。

---

## English

Adds a right-click context menu to JourneyMap's fullscreen map in GT New Horizons (Minecraft 1.7.10, verified on GTNH `2.9.0` and `2.9.2`), providing direct `/tp` teleportation and waypoint creation with `lwjgl3ify` / DPI-aware coordinate lookup.

- **Install**: Client-side only. Download `journeymap-quick-teleport-GTNH-<version>.jar` from [Releases](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest) and place it into `mods/`. Requires `/tp` permission in the world or server.
- **License**: [LGPL-3.0](LICENSE).
