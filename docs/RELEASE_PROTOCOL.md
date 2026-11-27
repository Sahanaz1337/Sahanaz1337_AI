# Sahanaz Open Beta 发布协议 v1

## 1. Release 通道与公告

- `v0.9.0-beta.N`（N 为递增正整数）为开放测试版。
- 每个 Beta Release 必须为 **prerelease**，且不得是 draft。
- 启动器读取 `GET https://api.github.com/repos/Sahanaz1337/Sahanaz1337_AI/releases?per_page=30`，按已发布的 `v0.9.0-beta.N` 中 N 最大者选择测试版。**不能使用** `/releases/latest`，该接口不包含预发布版。
- 用户公告显示来自选中 Release 的 `name`、`body`、`published_at`；这些文本仅用于展示，不得拼接为系统命令。
- GitHub API 可能被限流或无法访问：显示明确错误，不放宽签名验证。应使用条件请求/本地缓存控制请求次数。
- 公告与更新包必须在同一 Release 中；禁止跨 Release 混用资产。

## 2. 必需的 Release Assets

| Asset | 说明 |
|---|---|
| `SahanazBootstrapper.exe` | 供用户下载的 Windows GUI 修复/安装入口，独立 Authenticode 签名 |
| `manifest.json` | 待安装文件的完整声明、版本、序列号、大小和 SHA-256 |
| `manifest.sig` | 对 `manifest.json` **原始字节**的 RSA-PSS SHA-256 签名，Base64 文本 |
| `sha256-<SHA256>.bin` | 实际发行文件；按内容哈希寻址，一个文件一种固定哈希 |

一个 Release 必须包含全部资产，否则启动器拒绝安装。单个 Release 资产必须低于 GitHub 的 2 GiB 上限。

示例 `manifest.json`（仅格式示意，不是有效签名的发行文件）：

```json
{
  "schema": "sahanaz-openbeta/v1",
  "channel": "beta",
  "version": "v0.9.0-beta.1",
  "sequence": 1,
  "installer": "Installer/SahanazSetup.exe",
  "files": [
    {
      "path": "Installer/SahanazSetup.exe",
      "asset": "sha256-<64个十六进制SHA256>.bin",
      "sha256": "<64个十六进制SHA256>",
      "size": 0
    }
  ]
}
```

这里 `size:0` 与哈希都是占位示例，**不得拿来发布**。正式文件必须由私有 `ReleaseTool` 生成和签名。

## 3. 信任边界

1. 启动器通过固定域名查询官方仓库 Release，不从用户输入接受任何自定义更新源。
2. 用**编译进 EXE 的公钥**验证 `manifest.sig`，验证失败立即停止；不可信任从同一 Release 新下载的公钥来完成验证。
3. 签名清单中的 `version` 必须等于 Release tag，`channel` 必须为 `beta`；拒绝重复目标路径、相对路径穿越、未知资产名、过大资产、不合法扩展名。
4. 所有文件流式下载，核对下载字节数和 SHA-256 后才以原子移动进入单独的暂存区；损坏/缺失才重新下载。
5. 下载后仅运行在签名清单中列出的、**真实发布方代码签名已验证**的安装 EXE。安装器负责管理员提权、Windows 服务注册、原生文件和授权/保护校验。
6. 下载器本身不创建 Broker 服务、不伪造许可证、不更改 Guard/Runtime/45 PYD 规则。
7. 发布前的 Windows 机器必须验证所有 .exe/.dll 的 Authenticode 真实性及绑定产物版本，不把 QA 的私钥、环境变量、日志、令牌或未受保护源码放到公开 Release。
8. 更新签名私钥只能在发布方离线/安全环境中产生和保存。**不能将私钥写入这个公共仓库、GitHub Actions 或 Release Asset。**

## 4. 发布顺序

1. 在私有仓库独立工作分支构建分发用的原生正式安装器和完整签名资产。
2. 在 Windows 上生成一次独立的发行签名密钥，把**公钥**编译进 Bootstrapper。私钥在 Git 工作区之外保存。
3. 对发行文件运行私有 `ReleaseTool pack`，输出 `manifest.json`、`manifest.sig` 和散列命名的 assets。
4. 使用 `gh release create v0.9.0-beta.1 ... --prerelease --title ... --notes-file ...` 发布公告和资产。
5. 从**未安装过**的 Windows 测试机验证首次安装、服务注册、授权、增量修复、异常恢复及升级。
6. 验证完成后，再将单独签名的 `SahanazBootstrapper.exe` 提供给测试人员。

## 5. 当前状态

公开仓库已创建并接通 GitHub。**尚无经正式签名并验收的发行资产；不应向测试用户宣称可安装。**

