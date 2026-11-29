# Sahanaz AI — Open Beta

这是公开测试版的下载仓库。当前版本：[v0.9.1-beta.8](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases/tag/v0.9.1-beta.8)。

## 下载和安装

下载 [SahanazBootstrapper.exe](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases/download/v0.9.1-beta.8/SahanazBootstrapper.exe)，运行原版 Loader，打开 Counter-Strike 2 卡片并点击 **Download**。程序会下载缺失的分包、验证 RSA-PSS 发行清单与 SHA-256，安装独立的 OpenBeta Broker 服务，然后打开已安装的 Loader。缺少 Microsoft WebView2 时会从 Microsoft 安装。

Beta8 的第一方 Windows EXE/DLL/PYD **没有 Windows Authenticode 代码签名**，Windows 可能提示未知发布者。此版使用 RSA-PSS 签名清单、逐文件 SHA-256、原生模块哈希绑定和 Publisher Ed25519 清单进行发行完整性校验。RSA-PSS 清单签名不是 Windows 代码签名证书。

公开入口 → Download → 分包校验 → 安装 → Broker 服务运行 → 已安装 Loader 打开，已在干净 Windows 10 虚拟机验证。使用 **Load** 仍需有效卡密、真实服务器授权和设备策略；下载或安装不授予许可证。Beta8 的真实授权 Load 验收结果以发行说明的后续更新为准。

本仓库只存放公开分发文件与协议，不包含产品源码、授权服务器或私钥。详见 [发行协议](docs/RELEASE_PROTOCOL.md)。
