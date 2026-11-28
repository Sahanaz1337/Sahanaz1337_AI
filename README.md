# Sahanaz AI — Open Beta

> **2026-11-28 发行状态回读：尚未开放下载。** 当前公开 Release 仍为 0；原版 Loader 与 Web 前端已在维护者工作区完成构建，Windows 安装器及修复辅助程序也已完成未签名编译。正式签名成品、公开附件与完整用户端验收仍待完成。现有 QA 证书仅限内部测试，不能用于公开发行。详见 [公开发行状态交接](docs/HANDOVER_PUBLIC_RELEASE_STATUS_20261128.md)。


这是 Sahanaz AI 的**公开测试分发仓库**，不是源码仓库或许可服务器。

## 公测状态

**尚未发布可安装的 Beta Release。** 当前正在完成 Windows 安装器、独立 Broker 服务绑定、签名分包与全新机器安装验收。下载页：<https://github.com/Sahanaz1337/Sahanaz1337_AI/releases>。

## 用户使用方式（正式发布之后）

1. 下载并运行拥有有效 Windows Authenticode 签名的 `SahanazBootstrapper.exe`。
2. 启动器读取 GitHub Beta Release 公告（名称、日期、更新说明），使用编译进 EXE 的发行公钥验证签名清单。
3. 按 SHA-256 校验本地文件；只下载缺失/损坏文件所在的压缩分包 `sha256-<digest>.zip`；验证 ZIP 本身及每个解压文件。
4. 使用独立签名的 `SahanazSetup.exe` 在管理员许可后安装或修复到 `C:\Program Files\Sahanaz Security Open Beta`。安装器会二次验签清单，并事务化部署 Beta 专用 Windows Broker 服务。
5. 实际产品运行仍需经过 Sahanaz Broker/Guard/Runtime 和服务端授权。**下载文件不代表获得卡密或运行许可。**

## 发布协议 v2

- **公告**直接来源于 GitHub 的 Beta Release 页面，而不是 `/releases/latest`（GitHub 的 latest 不含 prerelease）。
- **已签名清单**：`manifest.json` + `manifest.sig`，RSA-PSS SHA-256。
- **资源包**：约 128 MiB 未压缩分组的 ZIP，按 `sha256-<ZIP_SHA256>.zip` 命名，受清单签名和 SHA-256 双重保护。
- **版本**：`v0.9.0-beta.1`、`v0.9.0-beta.2` 等；未完成的 Release 保持 Draft，不对外显示。
- **安装隔离**：不覆盖现有 QA 安装，Beta 独立安装目录及 Broker 服务。
- **公开安全边界**：禁止上传代码签名私钥、Publisher 种子、卡密数据库、私有源码、服务器配置、SSH 凭据、个人日志或未经审核的用户数据。

[发行与安全协议](docs/RELEASE_PROTOCOL.md)

正式 Release 发布后，这里才会提供可用的公测 EXE 和更新说明。
