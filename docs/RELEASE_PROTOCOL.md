# Sahanaz AI — 发行协议

## Version V1.0.0

本仓库提供 Windows x64 正式发行文件。请通过 [最新发行页面](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases/latest) 获取启动器。

## 安装与更新

- 普通安装仅需下载发行页面显示的 `SahanazLauncher.exe`。
- 启动器按需自动下载 10 个安装分包，并对安装及修复所需文件进行完整性校验。
- 需要管理员权限的安装操作由 Windows UAC 提示授权。
- 安装、更新和修复均使用正式发行清单；不需要用户安装编译工具。

## 发行资产

| 展示名称 | 用途 |
| --- | --- |
| SahanazLauncher.exe | Windows 启动器 |
| Sahanaz-Package-01.zip 至 Sahanaz-Package-10.zip | 安装与修复分包 |
| manifest.json | 签名发行清单 |
| manifest.sig | 分离发行签名 |

公开展示名称与内部签名发行标识分离。自动更新使用签名清单规定的文件名和版本标识，不应手动重命名分包或修改清单。

## 安全校验

- 使用 RSA-PSS 和 ML-DSA-65 验证发行清单。
- 使用 SHA-256 验证分包及文件的完整性。
- 安装器在安装前再次进行校验；校验失败不得继续安装。
- 发行签名与 Windows Authenticode 发布者身份验证是不同机制。

## 授权

GitHub 仅用于发行文件的公开分发。程序运行仍需要有效许可证及设备授权，授权结果由服务端验证。下载文件不代表已获得使用权限。

发行私钥、资产密钥、用户许可证和私有构建资料不属于公共发行内容。
