# DSH-WindowsDesktop

给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 官方源码自动打包 **Windows x64 安装程序** 的地方。

上游的 Release 只发源码包（`Source code (zip/tar.gz)`），没有现成的 Windows 安装器。这个仓库用 GitHub Actions 在云端盯着上游 Release，一有新版本就从源码构建出安装器，作为本仓库的 Release 发布出去——不需要任何人开电脑。

## 下载

到 [Releases](https://github.com/StellarFab/DSH-WindowsDesktop/releases) 取最新一个：

```
DeepSeek-Harness-<版本>-win-x64-unsigned.exe
```

- 版本号与上游 tag 一一对应：上游 `dsh-v0.2.3-alpha.3` → 这里 `0.2.3-alpha.3`。alpha / rc 也会跟进。
- **没有代码签名**（签名需要上游的 EV 硬件令牌，无法复刻）。首次运行 Windows 会弹 SmartScreen「已保护你的电脑」：点「更多信息」→「仍要运行」。
- 每个 Release 附带 `SHA256SUMS.txt`，可用 `Get-FileHash .\xxx.exe -Algorithm SHA256` 校验。

## 自动化是怎么跑的

工作流：[`.github/workflows/upstream-windows-build.yml`](.github/workflows/upstream-windows-build.yml)

1. **每 6 小时**（UTC 每 6 小时的 :17 分）检查 `deepseek-ai/deepseek-harness` 的最新 Release，包含 alpha / rc；也支持手动 `workflow_dispatch` 指定 tag。
2. 若本仓库已存在同名 Release 就直接跳过，不重复构建。
3. 用 GitHub 托管的 `windows-latest` 拉取该 tag 的源码，执行上游自己的打包脚本：
   ```powershell
   pnpm run package:desktop:win:x64 --check --unsigned
   pnpm run package:desktop:win:x64 --unsigned
   ```
   产物在 `apps/desktop/.desktop-build/targets/win-x64/unsigned-artifacts/`。
4. 把安装器与 SHA256 上传为 workflow artifact（保留 14 天），并创建 / 更新本仓库的 Release。

上游官方流水线跑在自托管机器上、需要 EV 签名令牌和内部 COS 上传权限，那部分无法复刻，所以这里固定走 `--unsigned` 分支。

本地打包所需的变量（`apps/desktop/.env.windows`，上游 `.gitignore` 掉的文件）由工作流生成，取值与官方安装包里烘焙的策略一致：

| 变量 | 值 |
| --- | --- |
| `DSH_DESKTOP_APP_ID` | `com.deepseek.dsh` |
| `DSH_DESKTOP_AUTO_UPDATE_ENV` | `production` |
| `DSH_DESKTOP_MANDATORY_UPDATE_PROD_ORIGIN` | `https://harness.deepseek.com` |
| `DSH_DESKTOP_WINDOWS_COMPRESSION_LEVEL` | `7`（0–9，越大包越小、打包越慢） |
| `DSH_DESKTOP_WINDOWS_PACK_CONCURRENCY` | `4` |

## 手动触发

```powershell
gh workflow run upstream-windows-build.yml -R StellarFab/DSH-WindowsDesktop
# 指定某个上游 tag（含 alpha／回溯旧版本）
gh workflow run upstream-windows-build.yml -R StellarFab/DSH-WindowsDesktop -f tag=dsh-v0.2.3-alpha.3
# 已存在 Release 也强制重建
gh workflow run upstream-windows-build.yml -R StellarFab/DSH-WindowsDesktop -f tag=dsh-v0.2.3-alpha.3 -f force=true
```

## 已知限制

- **未签名**：SmartScreen 会拦一次；企业环境可能被策略直接拦下。
- **有时延**：上游发版后最多 6 小时（cron 排队延迟另计）。
- **cron 会被停用**：公开仓库若连续 60 天没有任何提交活动，GitHub 会自动停用 `schedule` 触发器，届时收到通知邮件后手动点一次 Actions 或提交一次即可恢复。
- **单次构建 20–40 分钟**，超时上限设的是 330 分钟。
- 仓库里不放任何上游源码的修改：所有步骤都基于上游 tag 的原始内容，本仓库只贡献工作流。

## 目录

```
.github/workflows/upstream-windows-build.yml   # 唯一的自动化定义
```
