# DNSHE 域名自动续期助手

本项目是一个基于 GitHub Actions 的自动化脚本，旨在利用 **DNSHE 免费域名 API** 实现子域名的自动续期，并通过 **SMTP 邮件** 推送执行结果，确保您的免费域名永不过期。

**支持多账号**：可同时配置最多 10 个 DNSHE 账号，脚本依次处理每个账号下的所有域名，最终汇总为一封邮件报告。

## 🌟 功能特性

- **全自动续期**：每月 1 日自动执行续期操作。

- **多账号支持**：支持同时配置最多 10 个 DNSHE 账号，统一管理、统一报告。

- **多域名支持**：自动遍历每个账户下所有子域名进行批量续期。

- **智能续期**：先检查域名到期时间，仅对剩余天数不足 180 天的域名执行续期。

- **永不过期识别**：识别已设置为永不过期的域名，自动跳过续期。

- **故障隔离**：单个账号处理失败不会中断整体流程，其余账号继续执行。

- **即时通知**：通过 SMTP 邮件推送详细报告，所有账号结果汇总为一封邮件，按账号分段展示，清晰直观。

- **安全合规**：采用 GitHub Secrets 管理密钥，不在代码中硬编码敏感信息。

***

## 📝 更新说明

（2026-12-02）

- **修复自动续期失败**：GitHub 托管运行器镜像升级到 Ubuntu 26.04 后不再提供 Python 3.9，导致 `Set up Python` 步骤报错 `The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.`。工作流已改用 **Python 3.12**，并把 `actions/checkout` 与 `actions/setup-python` 升级到 `v7`（均运行在 Node 24 上），每月 1 日的定时任务恢复正常。
- **已验证**：手动触发了一次完整运行，Checkout / Set up Python / 安装依赖 / 执行续期脚本 / SMTP 邮件推送全部成功，并已收到汇总邮件。
- **对 Fork 用户的影响**：如果你之前 Fork 了本仓库，请同步更新 `.github/workflows/renew.yml` 中的 `python-version` 与 action 版本，否则你的定时任务仍会失败。

（2026-08-25）

- **多账号支持**：从单账号升级为多账号模式，支持同时配置最多 10 个 DNSHE 账号（`DNSHE_API_KEY_1` / `DNSHE_API_SECRET_1` 起，依次编号）。

- **账号间间隔**：相邻账号处理之间等待 2 秒，避免触发 API 速率限制。

- **故障隔离**：单个账号认证失败或处理异常时，仅在报告中标注该账号失败，不影响其他账号的续期。

- **汇总邮件**：所有账号的续期结果与到期信息汇总为一封邮件，按账号分段展示。

（2026-07-18）

- **智能续期**：先检查域名到期时间，仅对剩余天数不足 180 天的域名执行续期。

- **永不过期识别**：识别已设置为永不过期的域名，自动跳过续期。

- **通知优化**：推送消息分为两段——第一段展示本次续期结果，第二段汇总所有域名到期时间。

- **通知方式**：使用 SMTP 邮件发送执行报告。

***

## 🚀 快速上手

### 第一步：获取 API 密钥

1. 登录 [DNSHE](https://my.dnshe.com/)。

2. 进入 **"免费域名"** 页面。

3. 在底部的 **"API 管理"** 卡片中点击 **"创建 API 密钥"**。

4. 妥善保存获取到的 `API Key` 和 `API Secret`。

5. 如有多个 DNSHE 账号，依次登录每个账号并重复上述步骤，分别保存各账号的密钥。

### 第二步：准备 SMTP 邮箱

准备 SMTP 服务商提供的服务器地址、端口、账号和密码（部分服务商要求使用"客户端专用密码"或"授权码"）。常见配置如下：

| 服务商 | `SMTP_HOST` | `SMTP_PORT` | 加密方式 |
| ------ | ---------- | ----------- | -------- |
| QQ 邮箱 | `smtp.qq.com` | `465` | SSL |
| 163 邮箱 | `smtp.163.com` | `465` | SSL |
| Gmail | `smtp.gmail.com` | `587` | STARTTLS |

465 端口默认使用 SSL，其他端口默认使用 STARTTLS；也可以通过 `SMTP_USE_SSL` 和 `SMTP_USE_STARTTLS` 显式指定。

### 第三步：配置 GitHub 仓库

1. **Fork 本仓库** 或将脚本及工作流文件上传至您的私有仓库。
2. 进入仓库设置：**Settings** -> **Secrets and variables** -> **Actions**。
3. 点击 **New repository secret**，依次添加以下变量。

#### DNSHE 多账号密钥

支持配置多个账号，编号从 `1` 开始，最多 `10` 个。至少配置第 1 个账号，其余按需添加。

| 变量名称 | 说明 | 示例 |
| -------- | ---- | ---- |
| `DNSHE_API_KEY_1` | 第 1 个账号的 API Key | `cfsd_xxxxxxxxxx` |
| `DNSHE_API_SECRET_1` | 第 1 个账号的 API Secret | `yyyyyyyyyyyy` |
| `DNSHE_API_KEY_2` | 第 2 个账号的 API Key（可选） | `cfsd_aaaaaaaaaa` |
| `DNSHE_API_SECRET_2` | 第 2 个账号的 API Secret（可选） | `zzzzzzzzzzzz` |
| `DNSHE_API_KEY_3` ~ `DNSHE_API_KEY_10` | 第 3~10 个账号的 API Key（可选） | … |
| `DNSHE_API_SECRET_3` ~ `DNSHE_API_SECRET_10` | 第 3~10 个账号的 API Secret（可选） | … |

> **注意**：每个账号的 `API Key` 和 `API Secret` 必须成对配置；若只配置了其中一个，该账号会被跳过并在日志中给出警告。

#### SMTP 邮件通知

| 变量名称 | 说明 | 示例 |
| -------- | ---- | ---- |
| `SMTP_HOST` | SMTP 服务器地址 | `smtp.qq.com` |
| `SMTP_PORT` | SMTP 服务器端口 | `465` |
| `SMTP_USER` | SMTP 登录账号 | `your@qq.com` |
| `SMTP_PASSWORD` | SMTP 密码或授权码 | `xxxxxxxx` |
| `SMTP_FROM` | 发件人地址（可选，默认使用 `SMTP_USER`） | `your@qq.com` |
| `SMTP_TO` | 收件人地址，多个地址用英文逗号分隔 | `me@example.com` |
| `SMTP_USE_SSL` | 是否使用 SSL（可选） | `true` |
| `SMTP_USE_STARTTLS` | 是否使用 STARTTLS（可选） | `false` |

### 第四步：启用自动化

1. 点击仓库顶部的 **Actions** 选项卡。
2. 在左侧选择 **"DNSHE Domain Auto Renew"** 工作流。
3. 点击 **Run workflow** 手动触发一次，验证配置是否正确。

***

## 📅 运行计划

- **执行频率**：每月 1 日北京时间 08:00。

- **多账号处理**：脚本按编号顺序依次处理每个账号，相邻账号之间间隔 2 秒，避免触发速率限制。

- **速率限制**：脚本遵循 API 默认的 60 请求 / 分钟限制。

- **错误处理**：若某个账号续期失败（如认证失败、资源不存在等），仅在报告中标注该账号错误，其余账号继续处理；最终所有结果汇总为一封邮件。

- **未配置账号**：若未检测到任何 DNSHE 账号配置，脚本会输出提示并尝试发送通知邮件。

## ⚠️ 安全建议

- **密钥保护**：切勿将 `API Secret` 上传至公开代码库。

- **定期轮换**：建议定期在 DNSHE 后台使用 `regenerate` 操作更新密钥以增强安全性。

- **最小权限**：建议仅为该脚本配置必要的 API 访问权限。

- **多账号密钥**：每个账号的密钥独立管理，轮换时只需更新对应编号的 Secret，不影响其他账号。

***

## 🛠️ 故障排查：`Set up Python` 失败

如果你 Fork 的仓库在运行时看到如下错误：

```
The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

**原因**：GitHub 已将 `ubuntu-latest` 运行器从 Ubuntu 24.04 切换到 26.04，新版镜像及 `actions/python-versions` 清单中已移除 Python 3.9（该版本于 2025 年 10 月停止维护）。

**解决方式（二选一）**：

1. **推荐**：编辑 `.github/workflows/renew.yml`，把 `python-version: '3.9'` 改为 `python-version: '3.12'`，并将 `actions/checkout` / `actions/setup-python` 升级到 `v7`，提交后手动运行一次 `Run workflow` 验证。
2. **临时**：把 `runs-on: ubuntu-latest` 改为 `runs-on: ubuntu-24.04`，可继续使用旧镜像上的 Python 3.9；但旧镜像终将下线，不建议长期使用。

修改后可在 Actions 页面点击 `Run workflow` 立即验证。正常情况下约 20 秒内完成全部步骤，并在脚本结束后数秒至十几秒内收到 SMTP 汇总邮件（无论是否有域名需要续期，都会发一封汇总报告）。

***

## 🙏 致谢

本项目得以实现，特别感谢以下平台与技术的支持：

- [**DNSHE**](https://www.dnshe.com/)

- [**OpenCode**](https://github.com/nicepkg/opencode)

- [**DeepSeek**](https://platform.deepseek.com/usage)

- [**Google Gemini**](https://aistudio.google.com/)

***
