# Flycat Releases

本仓库只发布 **Flycat 客户端**安装包；所有发布资产统一使用 **`Flycat-`** 命名，不提供 FlClash 命名的别名。

## 最新版本：v0.1.5（macOS arm64 / macOS amd64 / Android arm64）

- Release：<https://github.com/lutian98/flycat-release/releases/tag/v0.1.5>
- 统一校验文件：[Flycat-0.1.5-SHA256SUMS](https://github.com/lutian98/flycat-release/releases/download/v0.1.5/Flycat-0.1.5-SHA256SUMS)

| 平台 | 架构 | 下载 | 大小 | SHA-256 |
|---|---|---|---|---|
| macOS | Apple 芯片 arm64 | [Flycat-0.1.5-macos-arm64.dmg](https://github.com/lutian98/flycat-release/releases/download/v0.1.5/Flycat-0.1.5-macos-arm64.dmg) | 45,619,651 bytes | `a2edaec8b2c05a1f55092ba69f9cfc8d37322090a4eb29f277e6d8e5d7a05a8a` |
| macOS | Intel x64 (amd64) | [Flycat-0.1.5-macos-amd64.dmg](https://github.com/lutian98/flycat-release/releases/download/v0.1.5/Flycat-0.1.5-macos-amd64.dmg) | 48,655,574 bytes | `0ecd985af421f1ecc66507c7c72a09f702ba17cd1b948d0f7f7b5f80ac3ff651` |
| Android | arm64-v8a | [Flycat-0.1.5-android-arm64.apk](https://github.com/lutian98/flycat-release/releases/download/v0.1.5/Flycat-0.1.5-android-arm64.apk) | 49,645,527 bytes | `b6f121f427356628faf6934edce1dd1e68c759f9e9d8a21d58c9245f3d898ef9` |

站点备用目录：<https://fc.363642.xyz/brand-assets/downloads/flycat/>（同名文件）。Windows 本轮未构建，最新仍为 v0.1.0。

### v0.1.5 更新
- **Flycat 页面美化（好看但精简准确）**：轻品牌氛围光背景；订阅主卡重做为玻璃质感（Flycat 徽标、柔光与光晕、两列指标、细进度条）；“生效中”等状态标签移到套餐名称右侧；欢迎头部精简（去掉“账号：”前缀）；单行紧凑区块标题；连接卡片按连接状态柔和着色与精简副标题；套餐入口、使用提示卡片重排并把“使用文档”移到标题行；登录/注册页 Logo 加柔光、标题字距与卡片留白更精致。
- 保留 v0.1.4 全部改进：菜单栏/托盘图标区分无代理（空心猫）、系统代理（实心猫）、TUN（盾牌勾）、安全模式（警告）；重启保登录、重登保留代理组选择、隐藏配置页/卡片、登录页与已登录页精简文案等。
- Android APK 仅包含 arm64-v8a 原生库，使用 Flycat 自签名 release 签名（APK v2 签名通过）；versionName `0.1.5`，versionCode `2026124105`（Flutter arm64 split 偏移 2000）。

### 安装与更新
- macOS `0.1.2`–`0.1.4`：在旧版“工具 → 关于”点“检查更新”，应发现 `v0.1.5` 并自动下载更新；更老版本或 Intel 请从本页手动下载安装包覆盖安装。
- Mac 测试包为 ad-hoc 签名/未公证；首次若提示无法验证开发者，在 Finder 右键 Flycat → 打开，或到“系统设置 → 隐私与安全性”允许。Apple 芯片选 arm64，Intel 选 amd64。
- Android：用系统浏览器下载 APK，按提示允许安装未知应用；首次开启连接时允许 VPN 权限。
- 使用教程：<https://fc.363642.xyz/#/knowledge>。
- 客户端基于 GPL-3.0 的 FlClash 修改，第三方组件保留各自许可证和版权声明。
