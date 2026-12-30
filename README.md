# DSH Windows Desktop

[![Build Windows installer from upstream](https://github.com/StellarFab/DSH-WindowsDesktop/actions/workflows/upstream-windows-build.yml/badge.svg)](https://github.com/StellarFab/DSH-WindowsDesktop/actions/workflows/upstream-windows-build.yml)
[![Latest release](https://img.shields.io/github/v/release/StellarFab/DSH-WindowsDesktop?include_prereleases&label=latest%20release)](https://github.com/StellarFab/DSH-WindowsDesktop/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#-下载)

自动为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 上游 Release 构建 **Windows x64 安装程序** 的仓库。

上游只发布源码包，没有现成的 Windows 安装器。本仓库通过 GitHub Actions 监视上游 Release，在云端把源码打包成 NSIS 安装器并发布到 [Releases](https://github.com/StellarFab/DSH-WindowsDesktop/releases)——不需要任何人开着电脑。

## ✨ 特性

- **自动跟进**：每 6 小时扫描上游 Release，alpha / rc / stable 都会构建
- **云端打包**：全程运行在 GitHub 托管的 `windows-latest` 上
- **版本对齐**：版本号与上游 tag 一一对应（`dsh-v0.3.0-rc.2` → `0.3.0-rc.2`）
- **完整性校验**：每个 Release 附带 `SHA256SUMS.txt`
- **不改源码**：构建直接基于上游 tag 原始内容

## 📥 下载

前往 [Releases](https://github.com/StellarFab/DSH-WindowsDesktop/releases) 选择需要的版本，下载：

```
DeepSeek-Harness-<版本>-win-x64-unsigned.exe
```

| 文件 | 说明 |
| --- | --- |
| `DeepSeek-Harness-<版本>-win-x64-unsigned.exe` | Windows x64 安装程序（未签名） |
| `SHA256SUMS.txt` | 安装程序的 SHA-256 校验值 |

## 🚀 安装

1. 下载并运行对应的 `.exe` 安装程序。
2. 首次运行可能被 Windows SmartScreen 拦截，点 **更多信息 → 仍要运行**。
3. 可选：校验文件完整性（见下方）。

> [!NOTE]
> 安装包 **没有代码签名**（签名需要上游的 EV 硬件令牌，无法复刻）。企业环境可能被策略直接拦截。

### 校验 SHA-256

```powershell
Get-FileHash .\DeepSeek-Harness-<版本>-win-x64-unsigned.exe -Algorithm SHA256
```

将输出与 Release 中的 `SHA256SUMS.txt` 对比即可。

## ⚙️ 自动化工作流

工作流定义在 [`.github/workflows/upstream-windows-build.yml`](.github/workflows/upstream-windows-build.yml)：

1. **定时扫描**：每 6 小时（UTC `:17`）对比 `deepseek-ai/deepseek-harness` 的全部非草稿 Release，找出本仓库自最早已有版本以来漏掉的所有版本（含 alpha / rc），按发布时间升序逐个构建。
2. **去重**：仅将本仓库已存在且带产物的 Release 视为已完成；空 Release 会自动补传，也可用 `force` 强制重建。
3. **构建**：检出对应 tag 的源码，在 `windows-latest` 上执行上游打包脚本：
   ```powershell
   pnpm run package:desktop:win:x64 --check --unsigned
   pnpm run package:desktop:win:x64 --unsigned
   ```
   产物位于 `apps/desktop/.desktop-build/targets/win-x64/unsigned-artifacts/`。
4. **发布**：将安装器与 SHA-256 上传为 workflow artifact（保留 14 天），并创建 / 更新本仓库的 Release。

上游官方流水线跑在自托管机器上、依赖 EV 签名令牌和内部 COS 上传权限，无法复刻，因此这里固定走 `--unsigned` 分支。工作流还会设置 `CL=/D_SILENCE_EXPERIMENTAL_COROUTINE_DEPRECATION_WARNINGS`，以兼容 VS2026 的 MSVC 对 `<experimental/coroutine>` 的报错。

本地打包所需的变量（`apps/desktop/.env.windows`，上游 `.gitignore` 忽略）由工作流生成：

| 变量 | 值 |
| --- | --- |
| `DSH_DESKTOP_APP_ID` | `com.deepseek.dsh` |
| `DSH_DESKTOP_AUTO_UPDATE_ENV` | `production` |
| `DSH_DESKTOP_MANDATORY_UPDATE_PROD_ORIGIN` | `https://harness.deepseek.com` |
| `DSH_DESKTOP_WINDOWS_COMPRESSION_LEVEL` | `7`（0–9，越大包越小、打包越慢） |
| `DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY` | `4` |

### 手动触发

```powershell
# 构建上游最新 Release
gh workflow run upstream-windows-build.yml -R StellarFab/DSH-WindowsDesktop

# 指定某个上游 tag（含 alpha / 回溯旧版本）
gh workflow run upstream-windows-build.yml -R StellarFab/DSH-WindowsDesktop -f tag=dsh-v0.3.0-rc.2

# 已存在 Release 也强制重建
gh workflow run upstream-windows-build.yml -R StellarFab/DSH-WindowsDesktop -f tag=dsh-v0.3.0-rc.2 -f force=true
```

## ⚠️ 已知限制

- **未签名**：SmartScreen 会拦一次；企业环境可能被策略限制。
- **有时延**：上游发版后最多 6 小时（cron 排队延迟另计）。
- **cron 会被停用**：公开仓库若连续 60 天无提交活动，GitHub 会自动停用 `schedule` 触发器；收到邮件后手动触发一次或提交一次即可恢复。
- **构建耗时**：单次约 20–40 分钟，超时上限 330 分钟。

## 📁 仓库结构

```text
.
├── .github/
│   └── workflows/
│       └── upstream-windows-build.yml   # 唯一的自动化定义
└── README.md
```

## 📄 说明

本仓库为社区非官方构建，与 DeepSeek 官方无关。安装程序基于上游源码原样打包，未做任何源码修改。
