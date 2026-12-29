# lyle（方屿）官方下载

本仓库仅用于托管 **lyle（方屿）** 的正式安装包、客户端更新清单与可选按需素材包，不含源代码。

## 下载安装

前往右侧 **[Releases 页面](https://github.com/yaChen920213/lylespace-releases/releases)**，选择最新版本（`v0.x.x`，请勿下载 `assets-v1` 素材包）：

- **macOS (Apple Silicon / arm64)**：下载 `.dmg` 安装包，打开后将 `lyle.app` 拖入「应用程序」文件夹。
- **Windows (x64)**：下载 `.exe` 安装包，双击一键安装并启动。

## 首次打开放行说明（未签名阶段）

目前测试分发版本尚未配置商业代码签名证书，首次从网络下载运行可能会触发系统安全提示：

### macOS
如提示「已损坏，无法打开」或「无法验证开发者」，请将 `lyle.app` 拖入「应用程序」后，打开终端执行：

```bash
xattr -cr /Applications/lyle.app
```

随后即可正常双击启动（也可在「系统设置 → 隐私与安全性」中点击「仍要打开」）。

### Windows
首次运行安装程序如弹出 Windows Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。

## 更新方式
- **Windows**：客户端支持自动检测更新与静默安装。
- **macOS**：客户端自动检测新版本并下载校验 `.dmg`，完成后拖入「应用程序」覆盖即可。
