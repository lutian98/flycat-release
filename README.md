# Flycat Releases

本仓库只发布 **Flycat 客户端**安装包；所有发布资产统一使用 **`Flycat-`** 命名，不再提供 FlClash 命名的兼容别名。源码私密维护，不在此仓库放置源码或凭据。

## 最新版本：v0.1.3（macOS Apple 芯片 arm64）

- Release：<https://github.com/lutian98/flycat-release/releases/tag/v0.1.3>
- 安装包：[Flycat-0.1.3-macos-arm64.dmg](https://github.com/lutian98/flycat-release/releases/download/v0.1.3/Flycat-0.1.3-macos-arm64.dmg)（45,601,302 bytes，SHA-256 `d95d251c175d62bf75d0c2d2494e3978db5824d40d656ad4eb9ce8539f5fd7e6`）
- 站点备用：<https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.3-macos-arm64.dmg>（请使用正确域名 `fc.363642.xyz`）
- 校验文件：[Flycat-0.1.3-SHA256SUMS](https://github.com/lutian98/flycat-release/releases/download/v0.1.3/Flycat-0.1.3-SHA256SUMS)

### v0.1.3 更新
- macOS 顶部菜单栏/托盘图标全部换成 Flycat 猫标（黑白模板剪影 + 蓝/紫/橙多状态）；登录/注册页去掉“登录后自动交付订阅，不用手动复制订阅地址。”文案。
- 资产统一 Flycat 命名；v0.1.1 / v0.1.2 中的 FlClash-* 别名已移除。
- 包含 v0.1.2：关于页只保留版本与更新、隐藏配置（Profiles）页与仪表盘配置卡片、登录页去使用提示、重登保留代理组选择、重启保持登录、未登录启动默认 Flycat 首页、退出时 AppKit 收尾缓冲。

### 安装与更新
- `0.1.2` 用户：在旧版“工具 → 关于”点击“检查更新”，应发现 `v0.1.3`，自动下载并校验更新。
- `0.1.0` 旧命名更新器已不再提供 FlClash 兼容资产，请从本页手动下载 Flycat DMG 覆盖安装一次。
- 手动安装：先退出 Flycat，打开 DMG 把 Flycat 拖入“应用程序”覆盖；测试包为 ad-hoc 签名/未公证，如被拦截请在 Finder 右键 → 打开。
- 使用教程：<https://fc.363642.xyz/#/knowledge>。

## 其他平台与历史版本

本版本只构建/发布 macOS arm64；Windows、Android、macOS Intel 不在本次构建范围。
- `v0.1.2`：macOS arm64（Flycat 命名）。
- `v0.1.1`：macOS arm64、macOS amd64、Android arm64（Flycat 命名）。
- `v0.1.0`：最初公开测试包（含 Windows 安装包与旧 Tauri 原型 zip；Windows 最新可用仍为 v0.1.0）。
