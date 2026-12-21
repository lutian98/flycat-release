# Flycat Releases

本仓库仅用于发布 **Flycat 自研统一客户端**（Windows / macOS / Android）的打包安装包；源码独立维护，不在此仓库，也不存放源码压缩包或登录凭据。

## 下载（v0.1.0 测试构建，Windows / macOS / Android）

> **2026-12-21 macOS 界面修订版已先行发布**：登录页密码框改进、Flycat 首页重新设计、首次启动提示暂时关闭、更换 Flycat 图标、修复仪表盘系统代理开关。macOS 版本号仍为 0.1.0，请下载覆盖安装；Windows/Android 后续同步，校验文件待全部平台更新后补齐。

- 最新 Release：<https://github.com/lutian98/flycat-release/releases/latest>
- 校验文件：[Flycat-0.1.0-SHA256SUMS](https://github.com/lutian98/flycat-release/releases/download/v0.1.0/Flycat-0.1.0-SHA256SUMS)

| 平台 | 架构 | GitHub 下载 | 站点备用下载 |
|---|---|---|---|
| macOS | Apple 芯片 arm64 | [DMG](https://github.com/lutian98/flycat-release/releases/download/v0.1.0/Flycat-0.1.0-macos-arm64.dmg) | [DMG](https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.0-macos-arm64.dmg?v=2026122102) |
| macOS | Intel x64 (amd64) | [DMG](https://github.com/lutian98/flycat-release/releases/download/v0.1.0/Flycat-0.1.0-macos-amd64.dmg) | [DMG](https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.0-macos-amd64.dmg?v=2026122102) |
| Windows | x64 (amd64) | [setup.exe](https://github.com/lutian98/flycat-release/releases/download/v0.1.0/Flycat-0.1.0-windows-amd64-setup.exe) | [setup.exe](https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.0-windows-amd64-setup.exe?v=2) |
| Android | arm64 | [APK](https://github.com/lutian98/flycat-release/releases/download/v0.1.0/Flycat-0.1.0-android-arm64.apk) | [APK](https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.0-android-arm64.apk?v=3) |

> **v0.1.0 中仍保留旧 Tauri 原型的 `Flycat-0.1.0-macos-arm64.zip`**。它仅用于对照/回退，不是本次统一客户端；Windows、macOS、Android 请下载上表的 DMG / setup.exe / APK。`Flycat-0.1.0-SHA256SUMS` 包含当前安装包的 SHA-256。

### 安装与使用

- **Windows**：双击 `Flycat-0.1.0-windows-amd64-setup.exe`；若出现 SmartScreen 未知发布者提示，点“更多信息 → 仍要运行”后按向导安装。
- **macOS**：打开对应架构的 DMG，把 **Flycat** 拖到“应用程序”；首次若提示无法验证开发者，右键 Flycat → 打开（或到“系统设置 → 隐私与安全性”允许）。Apple 芯片选 arm64，Intel 芯片选 amd64。
- **Android**：用系统浏览器下载 APK，按提示允许当前浏览器/文件管理器安装未知应用；安装后首次开启连接时允许系统 VPN 权限。
- 打开 Flycat 后，点击左侧/底部导航的 **Flycat** 标签进入 Flycat 首页：登录或注册 → 选择套餐并在应用内/浏览器收银台完成支付 → 套餐生效后自动更新订阅 → 首页“连接”卡片开启连接 → 到“代理”页选择节点。
- 详细图文步骤见站点使用文档：<https://fc.363642.xyz/#/knowledge>。

### 测试构建说明

- 当前 v0.1.0 为测试构建：**macOS 未使用 Apple Developer ID 签名、未公证；Windows 未做正式代码签名；Android 使用 Flycat 自签名 APK**。首次安装可能出现系统安全提示。
- 应用内账号、套餐购买、订阅交付基于本站 Xboard 接口；真实支付与账号安全请以站点说明为准，不要向任何人泄露密码、验证码或订阅地址。
- 正式签名/公证版发布后会替换测试构建，请优先从本 Release 页面或站点文档中的链接下载。

## 许可证与源码

- Flycat 统一客户端基于 **FlClash**（GPL-3.0）修改；旧 Tauri zip 原型基于 **Clash Verge Rev**（GPL-3.0）修改。项目保留 GPL-3.0 许可证。
- 本仓库只发布二进制安装包。根据 GPL-3.0，接收二进制分发的用户有权获得对应源码；对应源码单独保存在私密仓库，如需获取请通过 Flycat 站点（<https://fc.363642.xyz>）的工单/客服联系我们，我们会在合理范围内提供对应源码。
