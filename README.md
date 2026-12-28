# JourneyMap Quick Teleport - GTNH

[![Latest Release](https://img.shields.io/github/v/release/peco331/journeymap-quick-teleport-GTNH?label=Release&color=2f81f7)](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest)
[![License: LGPL-3.0](https://img.shields.io/badge/License-LGPL--3.0-blue.svg)](LICENSE)

为 GTNH（Minecraft 1.7.10）的 JourneyMap 全屏地图添加右键快捷传送菜单。

## 功能

在全屏地图（默认 `J` 键）任意位置点击鼠标右键弹出菜单：

- **传送到此处**：直接执行 `/tp` 并关闭地图，不弹出聊天输入框。
- **新建导航点**：打开 JourneyMap 导航点编辑器，自动填入目标坐标。

菜单标题显示鼠标所指坐标；指向已有导航点时显示导航点名称，并按该导航点高度传送。按 `Esc`、点击菜单外区域或再次右键关闭菜单。

适配 GTNH 2.9 的 `lwjgl3ify` 与 Windows DPI 缩放，悬停坐标与地图底部显示一致。传送基于 `/tp` 指令，需要当前世界或服务器开放该指令权限。

## 安装

1. 适用环境：GTNH `2.9.x`（已于 `2.9.0` / `2.9.2` 实测；Minecraft 1.7.10）。
2. 从 [Releases](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest) 下载 `journeymap-quick-teleport-GTNH-<版本>.jar`。
3. 放入客户端 `mods/` 目录后重启游戏。

仅需客户端安装，卸载时移除该 JAR。版本改动见 [CHANGELOG.md](CHANGELOG.md)。

## 构建

复制 `paths.example.json` 为 `paths.local.json`，填入本机 JDK、服务端以及启动器与客户端目录（也可通过 `JMQTP_JDK`、`JMQTP_SERVER_ROOT`、`JMQTP_LIBRARY_ROOT`、`JMQTP_CLIENT_ROOT` 环境变量指定），随后运行：

```powershell
.\build.ps1
```

## 许可证

以 [LGPL-3.0](LICENSE) 发布。本模组依赖 JourneyMap，不包含其代码。

---

## English

Adds a right-click menu to JourneyMap's fullscreen map in GT New Horizons (Minecraft 1.7.10, verified on GTNH `2.9.0` and `2.9.2`) with direct `/tp` teleportation and waypoint creation, supporting `lwjgl3ify` and Windows DPI scaling.

Client-side only: download `journeymap-quick-teleport-GTNH-<version>.jar` from [Releases](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest) and place it in `mods/`. Requires `/tp` permission. Licensed under [LGPL-3.0](LICENSE).
