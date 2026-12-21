# Flycat Releases

本仓库只发布 **Flycat 客户端**安装包；所有发布资产统一使用 **`Flycat-`** 命名，不提供 FlClash 命名的别名。

## 最新版本：v0.1.4（macOS Apple 芯片 arm64）

- Release：<https://github.com/lutian98/flycat-release/releases/tag/v0.1.4>
- 安装包：[Flycat-0.1.4-macos-arm64.dmg](https://github.com/lutian98/flycat-release/releases/download/v0.1.4/Flycat-0.1.4-macos-arm64.dmg)（45,614,560 bytes，SHA-256 `25e485488873d4ceeca014c9fd3a2e7ec71d285afd953745a30768d147d2a21a`）
- 站点备用：<https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.4-macos-arm64.dmg>
- 校验文件：[Flycat-0.1.4-SHA256SUMS](https://github.com/lutian98/flycat-release/releases/download/v0.1.4/Flycat-0.1.4-SHA256SUMS)

### v0.1.4 更新
- 顶部菜单栏/托盘图标按状态区分：**无代理=空心猫轮廓、系统代理=实心猫、TUN=实心猫+盾牌勾**、安全模式=实心猫+警告（macOS 模板剪影，以及彩色/Unix/Windows 对应状态）。
- Flycat 登录/注册页去掉“登录后自动交付订阅，不用手动复制订阅地址。”文案。
- Flycat 已登录页移除“我的订阅”“套餐状态与剩余权益”“套餐权益已生效，畅享稳定高速网络”三处文案。
- 发布资产继续 Flycat-only 命名。
- 包含 v0.1.3 / v0.1.2 改进：菜单栏与 Dock 使用 Flycat 图标、精简关于/工具页与配置页面/卡片、登录页去使用提示、退出重登保留代理组选择、重启保持登录、未登录启动默认 Flycat 首页。

### 安装与更新
- 已安装 `0.1.3`：在旧版“工具 → 关于”点“检查更新”，应发现 `v0.1.4` 并自动下载校验更新。
- 更老版本（尤其 0.1.0 旧更新器）：请先退出 Flycat，从这个页面手动下载 Flycat DMG 覆盖安装。
- 测试构建为 ad-hoc 签名/未公证；如被系统拦截请在 Finder 右键 Flycat → 打开。
- 使用教程：<https://fc.363642.xyz/#/knowledge>。

## 其他平台与历史版本

本版本只构建/发布 macOS arm64；Windows、Android、macOS Intel 不在本次构建范围。
- `v0.1.3` / `v0.1.2`：macOS arm64（Flycat 命名）。
- `v0.1.1`：macOS arm64、macOS amd64、Android arm64（Flycat 命名）。
- `v0.1.0`：最初公开测试包（Windows 安装包与旧 Tauri 原型 zip；Windows 最新可用仍为 v0.1.0）。
