# JourneyMap Quick Teleport - GTNH

[![Latest Release](https://img.shields.io/github/v/release/peco331/journeymap-quick-teleport-GTNH?label=Release&color=2f81f7)](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest)
[![License: LGPL-3.0](https://img.shields.io/badge/License-LGPL--3.0-blue.svg)](LICENSE)

为 GTNH（Minecraft 1.7.10）的 JourneyMap 全屏地图添加右键快捷传送菜单。

## 功能

在全屏地图（默认 `J` 键）点击右键弹出菜单：

- **传送到此处**：向鼠标所指坐标执行 `/tp`（需要 `/tp` 权限）；指向已有导航点时按该导航点高度传送。
- **新建导航点**：以鼠标所指坐标打开导航点编辑器。

## 安装

仅需客户端安装，适用 GTNH `2.9.x`（已于 `2.9.0` / `2.9.2` 实测）。从 [Releases](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest) 下载 `journeymap-quick-teleport-GTNH-<版本>.jar` 放入客户端 `mods/` 目录。版本改动见 [CHANGELOG.md](CHANGELOG.md)。

## 构建

复制 `paths.example.json` 为 `paths.local.json`，填入本机 JDK、服务端以及启动器与客户端目录（也可通过 `JMQTP_JDK`、`JMQTP_SERVER_ROOT`、`JMQTP_LIBRARY_ROOT`、`JMQTP_CLIENT_ROOT` 环境变量指定），随后运行：

```powershell
.\build.ps1
```

## 许可证

以 [LGPL-3.0](LICENSE) 发布。本模组依赖 JourneyMap，不包含其代码。

---

## English

Adds a right-click menu to JourneyMap's fullscreen map in GT New Horizons (Minecraft 1.7.10, verified on GTNH `2.9.0` and `2.9.2`) with `/tp` teleportation and waypoint creation.

Client-side only: download `journeymap-quick-teleport-GTNH-<version>.jar` from [Releases](https://github.com/peco331/journeymap-quick-teleport-GTNH/releases/latest) into `mods/`. Requires `/tp` permission. Licensed under [LGPL-3.0](LICENSE).
