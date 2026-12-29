# lylespace 官方下载

本仓库仅用于托管 **lylespace**（内置主 Agent lyle / 亦可）的正式安装包、客户端更新清单与可选按需素材包，不含源代码。

## 一键下载页（推荐发给同事 / 朋友）

👉 **打开中文下载页**：https://yachen920213.github.io/lylespace-releases/

或直接前往 **[最新正式版下载](https://github.com/yaChen920213/lylespace-releases/releases/latest)**：
- **macOS（M 芯片 / Apple Silicon）**：下载 `.dmg` 安装包，打开后将 `lyle.app` 拖入「应用程序」。
- **Windows（64 位）**：下载 `.exe` 安装包，双击一键安装并自动启动。
- 页面下方的 `.zip` / `.blockmap` / `.yml` / `Source code` 为客户端自动更新元数据，无需手动下载。

## 首次打开放行说明（测试版未商业签名）

### macOS
如提示「已损坏，无法打开」或「无法验证开发者」，将 `lyle.app` 拖入「应用程序」后，在终端运行：

```bash
xattr -cr /Applications/lyle.app
```

### Windows
首次运行安装程序如弹出 Windows Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。
