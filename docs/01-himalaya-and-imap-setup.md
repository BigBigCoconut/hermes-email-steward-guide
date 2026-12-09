# 01 - Himalaya CLI 与多邮箱 IMAP 安全接入

底层邮件收发与管理推荐使用 **Himalaya CLI（v2）**，一个轻量的命令行邮件客户端，原生支持多账号配置、JSON 输出以及从外部命令安全读取密码。

> **版本提醒**：本文所有示例按 **v2.2.x** 实测。v2 与 v1 的配置键完全不同，网上大量 v1 教程（`backend.*` / `message.send.backend.*`）在 v2 会被**静默忽略**，然后以 `configures no supported backend` 报错。如果你是从旧教程抄来的，见本节末尾的迁移对照。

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

在 `~/.config/himalaya/config.toml` 里，密码必须挂在**具体的 SASL 机制**下面，而不是账号根层：

```toml
imap.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/qq.pass"   # QQ / Gmail
imap.sasl.login.password.command = "cat ~/.hermes/secrets/mail/mail163.pass"  # 网易系
```

v1 的 `backend.auth.cmd`、以及网上常见误写的根层 `password.command` 在 v2 都**不生效**（后者实测会以 TOML 未知字段/缺 `passwd` 报错）。文件权限用 `chmod 600`，且不要放进任何 Git 仓库。

---

## 二、Himalaya v2 多账号配置示例（`~/.config/himalaya/config.toml`）

以下是一个脱敏后的双账号示例（按实际服务商的 IMAP/SMTP 地址、端口与认证方式调整）：v2 用 `imap.server` / `smtp.server` 一条 URL 写清协议、主机和端口，不再拆成 `backend.host` + `port` + `encryption`。

```toml
# QQ 邮箱：标准 SASL PLAIN + 16 位授权码
[accounts.qq_example]
default = true
email = "yourname@qq.com"
display-name = "你的名字"

imap.server = "imaps://imap.qq.com:993"
imap.sasl.plain.username = "yourname@qq.com"
imap.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/qq.pass"

smtp.server = "smtps://smtp.qq.com:465"
smtp.sasl.plain.username = "yourname@qq.com"
smtp.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/qq.pass"

# 网易 163：必须先完成 IMAP ID 握手，且部分账号要关掉 SASL-IR
[accounts.mail163_example]
email = "yourname@163.com"
display-name = "你的名字"

imap.id.auto = true
imap.id.fields.name = true
imap.id.fields.version = true
imap.id.fields.vendor = true
imap.id.fields.support-url = true
imap.sasl-ir = false

imap.server = "imaps://imap.163.com:993"
imap.sasl.login.username = "yourname@163.com"
imap.sasl.login.password.command = "cat ~/.hermes/secrets/mail/mail163.pass"

smtp.server = "smtps://smtp.163.com:465"
smtp.sasl.plain.username = "yourname@163.com"
smtp.sasl.plain.password.command = "cat ~/.hermes/secrets/mail/mail163.pass"
```

> 网易系（163 / 126 / Yeah）用 `imap.sasl.login`（LOGIN 机制）+ `imap.id.auto = true`，QQ / Gmail 用 `imap.sasl.plain`。Gmail 还需要在 Google 账号里生成 **应用专用密码**，两步验证账号不能用主密码走 IMAP。

### 验证连通性

`account list` 只解析配置、**不联网**，不能当作凭据有效的证据。要实测请用：

```bash
himalaya --account qq_example account check     # 会真的连 IMAP + SMTP
himalaya --account qq_example mailbox list      # 成功说明 登录 + LIST 通过（不 SELECT）
himalaya --account qq_example envelope list -s 5   # 这一步才真正 SELECT 收件箱
```

`account check` 正常输出形如：

```text
Account: qq_example
  imap: OK
  smtp: OK
```

---

## 三、常见避坑清单

1. **v1 → v2 配置迁移对照**（照抄旧教程必踩）：

   | v1 | v2.2.x |
   | :--- | :--- |
   | `backend.type = "imap"` | 整段删除（由 `imap.*` 键隐式决定） |
   | `backend.host` / `backend.port` / `backend.encryption.type` | `imap.server = "imaps://host:993"` |
   | `backend.login` | `imap.sasl.plain.username` |
   | `backend.auth.cmd` | `imap.sasl.plain.password.command` |
   | `message.send.backend.host` 等 | `smtp.server = "smtps://host:465"` |
   | `himalaya folder list` | `himalaya mailbox list` |
   | `--folder <名>` | `-m / --mailbox <名>` |
   | `envelope list --output json` | 全局开关 `--json`（v2 没有 `--output`） |

2. **`envelope list --json` 的 `flags` 是对象数组**，不是字符串数组：

   ```json
   "flags": [{"raw": "\\Seen", "iana": "seen"}]
   ```

   未读时是 `[]`。判断已读要取 `iana`（或 `raw` 去掉反斜杠），直接写 `"seen" in flags` 会永远为假 —— 已读邮件全被当成未读，未读数会虚高。

3. **`message read` 默认不会把邮件标成已读**，只有显式加 `--seen` 才会写 `\Seen`。所以用 Himalaya 做扫描/摘要不需要 `BODY.PEEK`；只有自己拿 `imaplib` 抓正文时才必须用 `BODY.PEEK[]`。

4. **关键词搜索**在 v2 是独立子命令 `himalaya envelope search <query>`（支持 `from` / `to` / `date` 等条件）。部分国内企业邮箱或老旧 IMAP 服务端对服务端 `SEARCH` 支持不稳定，拉回最近 N 封信封在本地过滤往往更稳。

5. **授权码识别防错**：如果授权码是通过截图发给 Agent 识别的，注意 `0/O`、`1/l/I`、`Z/2` 等易混字符；一次认证失败先复查字符，避免反复试错触发邮箱风控锁定。

6. **网易系常见限制**：开启 IMAP 后若遇到 `Unsafe Login` 提示，需要检查邮箱安全设置或客户端标识，确认服务商已允许标准 IMAP/SMTP 协议访问。
