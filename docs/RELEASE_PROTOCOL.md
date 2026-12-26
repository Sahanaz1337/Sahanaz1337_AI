# Windows x64 发行与校验

[文档中心](README.md) · [反馈指南](../SUPPORT.md) · [最新发行页](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases/latest) · [Beta72 发行记录](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases/tag/v0.9.1-beta.72)

## 如何核对版本

发行标签、启动器和分包使用同一批次。2026-12-26 核对的 Beta72 标签为 `v0.9.1-beta.72`，该页面列出 22 个上传的文件。下表记录这一版的文件名与数量，其他版本以各自清单为准。

| 文件 | 数量 | 用途 |
| --- | ---: | --- |
| `Sahanaz-Beta72-Launcher.exe` | 1 | 安装、更新和修复入口 |
| `Sahanaz-Beta72-Package-01.zip` 至 `Sahanaz-Beta72-Package-19.zip` | 19 | 启动器按需获取的分包 |
| `manifest.json` | 1 | 版本、分包和文件清单 |
| `manifest.sig` | 1 | 清单的分离签名 |

## 核对下载文件

在下载目录打开 PowerShell，计算启动器的 SHA-256。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Sahanaz-Beta72-Launcher.exe
```

GitHub 为 Beta72 启动器登记的文件大小为 120,836,096 字节，SHA-256 为

```text
e37a7cbe1c74e6ea87d88c809885fec96bc9b7a693e3b82265a99f9ca93193b9
```

这个值来自 GitHub 发行资产元数据，仅适用于上述文件。若摘要不同，请核对发行标签并从该版发行页重新获取文件。保留原文件名，由启动器处理分包和修复。

## 安装器与授权

发行协议规定使用 RSA-PSS、ML-DSA-65 校验发行清单，使用 SHA-256 核对分包和文件。校验失败时应中止安装。Windows 显示的发布者信息由 Authenticode 签名决定。需要管理员权限的操作会触发 UAC 提示。

运行授权由服务端单独确认。公开页面只记录发行文件及版本说明。反馈问题时请勿附带许可证、设备凭据、登录令牌或个人完整日志。
