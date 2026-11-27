# Sahanaz AI — Open Beta

这个**公开仓库只负责开放测试分发**，不是产品源代码仓库，也不是授权服务器。

## 用户下载

- [Releases / 测试版公告与下载](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases)
- 下载经过发布方代码签名的 `SahanazBootstrapper.exe`。
- 启动器读取已发布的 Beta Release 公告、检查本地文件并按需下载缺失或损坏的发行资源。
- 首次安装需要发布方签名的 `SahanazSetup.exe` 完成 Windows 服务安装；**不能通过复制文件绕过安装或授权流程**。
- 运行时仍需通过 Sahanaz 服务端许可和本机 Broker 校验。GitHub 无权授予使用权限。

**尚未发布首个可安装 Beta Release。不要把本仓库里的示例或空资产视为正式安装包。**

## 版本分发约定

- **Beta Release**：`v0.9.0-beta.1`、`v0.9.0-beta.2` 等，均设置 GitHub `prerelease=true`。
- 发行清单：`manifest.json`（含 `schema`、`channel=beta`、`version`、`sequence`、`installer`、各文件的相对路径、SHA-256、长度、Release Asset 名）。
- 发行签名：`manifest.sig`，对 `manifest.json` 原始 UTF-8 字节进行 **RSA-PSS SHA-256** 签名，启动器内置匹配的公钥。
- 实际文件：用 `sha256-<digest>.bin` 命名的 Release Assets，由**已签名的清单**映射到正确安装相对路径。
- 公告：直接读取 GitHub Release 的 `name`、`published_at` 和 `body`。
- 下载失败：安全停止，绝不把不完整、未验签的文件交给安装器。
- **私钥、签名证书、源代码、服务端配置、卡密和用户个人数据禁止上传公开仓库。**

[发行规范与操作步骤](docs/RELEASE_PROTOCOL.md)

## 服务及安全边界

所有文件从 GitHub 下载并不代表它们被授权运行：发行文件需要清单签名与文件哈希一致；正式 Windows 安装器还应保持现有 Authenticode、Broker/Guard/Runtime 绑定与服务端授权验证。用户配置、账号凭据与本机日志不属于 GitHub 发布资产。

本仓库用于测试分发。如尚未有 Release，请等待发布方公告。
