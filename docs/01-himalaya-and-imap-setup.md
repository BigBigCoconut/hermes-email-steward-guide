# 01 - Himalaya CLI 与多邮箱 IMAP 安全接入

底层邮件收发与管理推荐使用 **Himalaya CLI（推荐 v3.0.0+）**，一个轻量的命令行邮件客户端，原生支持多账号配置、`--json` 结构化输出、内置 `himalaya mcp` 服务以及从外部命令安全读取密码。

> **版本说明**：Himalaya 已于 2026-11-26 发布 **v3.0.0**。本文配置示例已按 v3 官方 `config.sample.toml` 规范更新（同时向下兼容 v2 的核心 `imap.*` / `smtp.*` 字段；**旧版 v1 的 `backend.*` 和 `message.send.backend.*` 写法在 v3 中会被直接拒绝报错**）。

---

## 一、凭证安全原则：只用独立授权码，不交邮箱主密码

国内主流个人邮箱（QQ、163、126、Yeah）和多数企业/海外邮箱，都支持在网页端“设置 → 账户安全 / POP3/IMAP/SMTP”中开启 IMAP 并生成**独立授权码（或客户端专用密码 / App Password）**：

- **与登录主密码隔离**：即使本地机器凭证需要轮换或废止，直接去网页端注销对应授权码即可，不影响邮箱主账号登录。
- **单向生成、只显示一次**：用户自己在网页端开启 IMAP 并通过短信/二步验证拿到授权码后，交给 Agent 写入本地隔离凭证文件，全程不需要在聊天里暴露主密码。

### 本地隔离凭证建议

不要把密码或授权码明文写进 `config.toml` 或提交进任何仓库，建议统一存放在权限受限的目录中：

```text
~/.hermes/secrets/mail/
├── qq.pass       (chmod 600)
├── mail163.pass  (chmod 600)
└── work.pass     (chmod 600)
```

在 `~/.config/himalaya/config.toml` 中通过 `password.command`（命令读取方式）按需读取对应 `.pass` 文件，不要把密码明文写进 `password.raw`。

---

## 二、Himalaya v3 多账号配置示例（`~/.config/himalaya/config.toml`）

以下是一个脱敏后的双账号示例结构（依据 Himalaya v3.0.0 官方 `config.sample.toml` 编写，请根据实际邮箱服务商的 IMAP/SMTP 地址调整）：

```toml
[accounts.qq_example]
default = true
email = "yourname@qq.com"
display-name = "你的名字"

# IMAP（不写协议前缀默认隐式 TLS 993 端口；明文 143 才写 imap://host）
imap.server = "imap.qq.com"
imap.id.auto = true   # 登录后自动发送 IMAP ID（QQ / 163 等国内邮箱建议开启）
imap.sasl.plain.username = "yourname@qq.com"
imap.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/qq.pass"

# SMTP（不写协议前缀默认隐式 TLS 465 端口）
smtp.server = "smtp.qq.com"
smtp.sasl.plain.username = "yourname@qq.com"
smtp.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/qq.pass"

[accounts.mail163_example]
email = "yourname@163.com"
display-name = "你的名字"

imap.server = "imap.163.com"
imap.id.auto = true   # 163 邮箱防 Unsafe Login 拦截关键项
imap.sasl.plain.username = "yourname@163.com"
imap.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/mail163.pass"

smtp.server = "smtp.163.com"
smtp.sasl.plain.username = "yourname@163.com"
smtp.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/mail163.pass"
```

### 验证连通性

配置完成后，对每个账号执行检查命令确认可读可连：

```bash
himalaya -a qq_example account check
himalaya -a qq_example mailbox list
```

> 提示：v3 还原生自带 `himalaya mcp`（stdio MCP 服务，默认仅暴露只读工具，需写/发邮件才显式传 `--allow-write` / `--allow-send`），如果你的 Agent 走 MCP 接入也可以直接复用同一份 `config.toml`。

---

## 三、常见避坑清单（含 v3 升级变化）

1. **Himalaya v3 与旧版（v1 / v2）语法与配置差异**：
   - **配置严格校验（v3 新增）**：未知的配置键会直接报错退出；v1 的 `backend.*`、`message.send.backend.*`、`folder.alias`、以及 v2 的 `table` / `*-color` / `envelope.list.datetime-relative` / `m2dir` / `himalaya configure` 向导均已移除。仅保留最多一个 `default = true` 账号。
   - **配置路径与参数**：v3 不再读取 `HIMALAYA_CONFIG` 环境变量，请使用 `-c <path>`；账号参数为 `-a <account>`，文件夹参数为 `-m <文件夹名>`（如 `-m INBOX`），文件夹列表命令为 `himalaya mailbox list`。
   - **搜索语法变化（v2 → v3）**：v3 的 `envelope search` 改用类 query 语法且排序用 `--sort`：
     - `from alice` → `from:alice`
     - `subject "周报"` → `subject:"周报"`
     - `flag seen` / `not flag seen` → `is:read` / `is:unread`
     - `after 2026-11-14` → `date:2026-11-15..`（`date:2d` 表示近 2 天）
     - `order by date desc` → `--sort newest-first`
   - **JSON 输出变化（v3）**：字段名统一改为 camelCase（如 `messagesTotal`、`nextPage`、`threadId`）；`--json` 失败时带稳定错误码 `code`；部分国内企业邮箱对服务端 `SEARCH` 支持不稳定，拉回最近 N 封信封在本地过滤依然最稳。
   - 完整迁移细节可参考官方 [MIGRATION.md](https://github.com/pimalaya/himalaya/blob/v3.0.0/MIGRATION.md)。
2. **授权码识别防错**：
   - 如果授权码是通过截图发给 Agent 识别的，注意 `0/O`、`1/l/I`、`Z/2` 等易混字符；一次认证失败先复查字符，避免反复试错触发邮箱风控锁定。
3. **网易系 163/126/Yeah 常见限制**：
   - 开启 IMAP 后若遇 `Unsafe Login` 提示，在 Himalaya v3 中务必在对应账号下开启 `imap.id.auto = true`，让客户端在登录后自动发送标准 IMAP ID 声明即可通过验证。
