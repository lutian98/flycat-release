# Flycat Desktop Releases

本仓库仅用于发布 **Flycat 桌面客户端打包好的安装包**。源码独立维护，不在此仓库。

## 下载

- [最新 Release](https://github.com/lutian98/flycat-release/releases/latest)
- v0.1.0 macOS（Apple Silicon / arm64）：
  [Flycat-0.1.0-macos-arm64.zip](https://github.com/lutian98/flycat-release/releases/download/v0.1.0/Flycat-0.1.0-macos-arm64.zip)
- 国内/站点备用下载（同一文件）：
  <https://fc.363642.xyz/brand-assets/downloads/flycat/Flycat-0.1.0-macos-arm64.zip>

Windows 安装包尚未发布，请关注后续 Release；目前不要下载旧版或第三方“Clash Verge”安装包。

### macOS 安装说明

1. 下载 zip 并解压得到 `Flycat.app`，拖入“应用程序”文件夹。
2. 当前 v0.1.0 是 **ad-hoc 签名的测试包，未使用 Apple Developer ID 签名、未公证**。首次打开若被 Gatekeeper 阻止，可在 Finder 中对 `Flycat.app` 右键选择“打开”，再到“系统设置 → 隐私与安全性”中允许；或仅在信任来源后执行 `xattr -dr com.apple.quarantine /Applications/Flycat.app`。
3. 打开 Flycat，登录后按应用内教程操作。官方签名与公证版发布后会替换此测试包。

### 校验值（v0.1.0 macOS arm64 zip）

- 大小：60,638,934 bytes
- SHA-256：`2f4bbb4bc15892766c7d9dd7a1e3b4a58dd915221811075c8aeecfaf49a83a06`

## 说明

- Flycat 基于 Clash Verge Rev 修改，许可证为 GPL-3.0；本仓库发布的是二进制安装包。根据 GPL-3.0，接收二进制分发的用户有权获得对应源码；如需对应源码，请通过 Flycat 站点（<https://fc.363642.xyz>）的工单/客服联系我们获取，我们会在合理范围内提供对应源码。
- 下载加速：除 GitHub Releases 外，可使用上面的 `fc.363642.xyz` 镜像；后续可再接入 CDN。
- 本仓库不存放源码、源码压缩包或任何登录凭据。
