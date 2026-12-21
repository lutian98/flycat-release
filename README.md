# Flycat Releases

本仓库只发布 **Flycat 客户端**安装包（Flutter 统一客户端，基于 FlClash 改造）；源码私密维护，不在此仓库存放源码或登录凭据。

## 最新版本：v0.1.2（macOS Apple 芯片 arm64）

- Release：<https://github.com/lutian98/flycat-release/releases/tag/v0.1.2>
- 安装包：[Flycat-0.1.2-macos-arm64.dmg](https://github.com/lutian98/flycat-release/releases/download/v0.1.2/Flycat-0.1.2-macos-arm64.dmg)（45,582,393 bytes，SHA-256 `779485cf2aa705902e4f13940a6681c42a4394eb6c88e22b497b24ecaa66f226`）
- 站点备用：<https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.2-macos-arm64.dmg>
- 校验文件：[Flycat-0.1.2-SHA256SUMS](https://github.com/lutian98/flycat-release/releases/download/v0.1.2/Flycat-0.1.2-SHA256SUMS)
- 为兼容旧版更新器同时提供 `FlClash-0.1.2-macos-arm64.dmg` 与 `FlClash-0.1.2-SHA256SUMS`（内容与 Flycat 文件完全相同，仅前缀不同）。

### v0.1.2 更新
关于/工具页只保留版本与更新相关、隐藏“更多/其他贡献者/GPL 标签”；工具页与首次启动去掉免责声明入口；隐藏配置（Profiles）导航页；仪表盘隐藏配置卡片；登录/注册页去掉使用提示；退出重登保留代理组选择；重启保持登录态；未登录启动默认 Flycat 页面；退出时增加 AppKit 收尾缓冲（整个 Dock 卡顿待真机复测）。

### 安装与更新
- **优先应用内检查更新**：已安装 `0.1.0` / `0.1.1` 的用户，在旧版里点击“检查更新”，应看到 `v0.1.2`，确认后自动下载、校验 SHA-256 并替换 `/Applications/Flycat.app`。
- **手动安装**：打开 DMG，把 Flycat 拖到“应用程序”覆盖旧版本；先退出正在运行的 Flycat。测试构建为 ad-hoc 签名/未公证，如提示无法验证开发者，请在 Finder 右键 Flycat → 打开，或到“系统设置 → 隐私与安全性”允许。
- 详细使用教程：<https://fc.363642.xyz/#/knowledge>。

## 其他平台与历史版本

本版本只构建/发布 macOS arm64；Windows、Android、macOS Intel 不在此次构建范围。此前资产仍保留在各自 Release：

- `v0.1.1`：macOS arm64、macOS amd64、Android arm64（`Flycat-0.1.1-…` 及兼容别名）。
- `v0.1.0`：最初公开测试包（含 Windows 安装包与旧 Tauri 原型 zip；Windows 最新可用仍为 v0.1.0）。
- 下载其他版本请到 Release 页面按版本号选择。
