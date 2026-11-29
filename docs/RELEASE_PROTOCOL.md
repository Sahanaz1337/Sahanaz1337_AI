# Sahanaz Open Beta — Release v2 分包发行协议

**当前状态（2026-11-29）：[v0.9.1-beta.8](https://github.com/Sahanaz1337/Sahanaz1337_AI/releases/tag/v0.9.1-beta.8) 已公开。** 它是 RSA-PSS 完整性保护的无 Windows Authenticode 签名公测版；真实授权 Load 与更广泛设备兼容性另行验收。

## Release 公告与标签

- 版本标签：`v0.9.1-beta.8`，后续版本递增序号。
- Beta8 的 RSA-only 渠道使用 `prerelease=false`，旧版 Authenticode 渠道筛选 `prerelease=true`；两种客户端不会互相选到对方的包。发布前必须保留 `draft=true`。
- 启动器查询 `GET https://api.github.com/repos/Sahanaz1337/Sahanaz1337_AI/releases?per_page=30`，按自身渠道筛选已发布 Beta 的最高版本/序号。
- 公告直接使用所选 Release 的 `name`、`body`、`published_at`，这些字段不参与程序命令拼接，也不能替代文件完整性签名。

## Release Assets（不再逐文件上传 8,477 个附件）

| 名称 | 内容 |
|---|---|
| `SahanazBootstrapper.exe` | 原版 Windows x64 Loader 入口；Beta8 无 Authenticode，字节与清单中的 `Launcher/vectorlock_nl_original.exe` 完全一致 |
| `manifest.json` | 签名发行文件清单，逐文件相对路径、大小与 SHA-256，另包含多个 ZIP 分包哈希 |
| `manifest.sig` | 对 `manifest.json` **原始字节**的 RSA-PSS SHA-256 签名（Base64） |
| `sha256-<digest>.zip` | 128 MiB 左右未压缩分组生成的内容寻址 ZIP；实际 Release Asset 必须小于 2 GiB |

用户只下载缺失或损坏文件所在的分包，解压后**逐文件复查 SHA-256**；分包 ZIP 自身也要校验 SHA-256。临时文件校验成功后才原子移入独立下载暂存目录。

### 签名清单结构

```json
{
  "schema": "sahanaz-openbeta/v2",
  "channel": "beta",
  "version": "v0.9.0-beta.1",
  "sequence": 1,
  "installer": "Installer/SahanazSetup.exe",
  "installation": {
    "directory": "Sahanaz Security Open Beta",
    "service": "SahanazBrokerSecurityOpenBeta",
    "service_argument": "--service"
  },
  "bundles": [
    {
      "asset": "sha256-<ZIP_SHA256>.zip",
      "sha256": "<ZIP_SHA256>",
      "size": 1000
    }
  ],
  "files": [
    {
      "path": "Installer/SahanazSetup.exe",
      "bundle": "sha256-<ZIP_SHA256>.zip",
      "sha256": "<EXE_SHA256>",
      "size": 100
    }
  ]
}
```

以上只是结构示例；SHA 和大小是占位，**不是实际 Beta8 下载数据**。真实数据在 Beta8 Release 的 `manifest.json` 中；私有发布工具通过实际文件流式计算 SHA，再使用离线发行私钥签名。

## 首次安装、升级、修复

1. 启动器内置可信发布方**公钥**，验证 PSS 后才能解析清单和任何 URL。安装器中也需内置同一公钥，并在提升权限后重新验签；
2. 下载只写入当前 Windows 用户的隔离临时目录，不碰已安装的签名 V091 QA；
3. 按签名清单逐 ZIP 验证大小、SHA，检查每条 ZIP 路径，拒绝 ZIP Slip、重复路径、软连接和未声明文件，逐文件校验长度与 SHA；
4. `SahanazSetup.exe` 由 RSA-PSS 发行清单锁定 SHA，安装器提升权限后再次验签和逐文件校验。Beta8 第一方 PE 无 Authenticode；Microsoft WebView2 安装器仍验证微软的有效签名，管理员授权由 Windows UAC 正常提出；
5. 安装器固定使用 `C:\Program Files\Sahanaz Security Open Beta` 和独立服务 `SahanazBrokerSecurityOpenBeta`，**不能使用或覆盖**冻结 QA 的 `SahanazBrokerSecurityV091QA`；
6. 安装器在内存中核验完成后物理复制到同卷 incoming 暂存树，哈希回读，停止指定 Beta 服务后事务改名并注册/启动；失败保留旧安装备份并尝试回滚；
7. 发行文件身份、Publisher Ed25519 保护文件、Launcher/Broker/Guard/Runtime 授权与路径绑定必须由签发构建和全新 Windows 机器验收，**不能通过复制 QA 原生 EXE 伪造 Beta 重绑定成功**；
8. 默认不开启任何授权绕过。Github 只用于公共文件下载，不决定许可证是否有效。

## 私钥、日志和构建范围

- 公共仓库禁止上传签名私钥、发行证书私钥、Publisher 资产种子、卡密数据库、SSH 配置、个人配置、QA 原始构建目录、未审核 Python 源文件和私有审计报告。
- 私有源码工程：`Sahanaz1337/Sahanaz1337_Delivery` 下 `work/openbeta-bootstrapper-20261127` 的 `Source/openbeta-bootstrapper/`。
- Beta8 构建需要 Windows .NET 10 SDK、Rust 工具链和本地保管的 RSA-PSS encrypted PEM/Publisher Ed25519 身份；用户安装不需要这些开发工具。每次发布前由 `ReleaseTool verify-bundles` 检查每个压缩包与内部完整清单，发行脚本确认 51 个第一方 PE 均未混入 QA/测试证书。未来若启用 Windows Authenticode 渠道，须使用合格的发行证书。

## 发布条件

Beta8 公开前已完成 RSA-PSS/逐文件校验、45 PYD Publisher 清单、51 PE 身份审计、干净 Windows 10 VM 首装，以及从公开 Loader 点击 Download 后自动安装和服务启动的实测。真实授权 Load、升级回滚与断网损坏恢复仍需单独记录，不得因安装通过就宣称这些环节已通过。

**2026-11-27：已有原 V091 QA 审计：50/50 Authenticode 有效、Broker SCM 配置匹配、45 PYD 与 .sahsec 配对、8,477 个安装文件（约 1.04 GiB）。这些结果仅证明原 QA 环境状态，不能作为独立 Beta 新装测试结果。**
