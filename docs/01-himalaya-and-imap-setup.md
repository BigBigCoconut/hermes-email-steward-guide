# 01 - Himalaya CLI 与多邮箱 IMAP 安全接入

底层邮件收发与管理推荐使用 **Himalaya CLI（v2）**，一个轻量的命令行邮件客户端，原生支持多账号配置、JSON 输出以及从外部命令安全读取密码。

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

在 `~/.config/himalaya/config.toml` 中通过 `password.cmd`（或 `password.raw` 之外的命令读取方式）按需读取对应 `.pass` 文件。

---

## 二、Himalaya v2 多账号配置示例（`~/.config/himalaya/config.toml`）

以下是一个脱敏后的双账号示例结构（请根据实际邮箱服务商的 IMAP/SMTP 地址、端口与认证方式调整）：

```toml
[accounts.qq_example]
default = true
email = "yourname@qq.com"
display-name = "你的名字"

backend.type = "imap"
backend.host = "imap.qq.com"
backend.port = 993
backend.encryption.type = "tls"
backend.login = "yourname@qq.com"
backend.auth.type = "password"
backend.auth.cmd = "cat ~/.hermes/secrets/mail/qq.pass"

message.send.backend.type = "smtp"
message.send.backend.host = "smtp.qq.com"
message.send.backend.port = 465
message.send.backend.encryption.type = "tls"
message.send.backend.login = "yourname@qq.com"
message.send.backend.auth.type = "password"
message.send.backend.auth.cmd = "cat ~/.hermes/secrets/mail/qq.pass"

[accounts.mail163_example]
email = "yourname@163.com"
display-name = "你的名字"

backend.type = "imap"
backend.host = "imap.163.com"
backend.port = 993
backend.encryption.type = "tls"
backend.login = "yourname@163.com"
backend.auth.type = "password"
backend.auth.cmd = "cat ~/.hermes/secrets/mail/mail163.pass"

message.send.backend.type = "smtp"
message.send.backend.host = "smtp.163.com"
message.send.backend.port = 465
message.send.backend.encryption.type = "tls"
message.send.backend.login = "yourname@163.com"
message.send.backend.auth.type = "password"
message.send.backend.auth.cmd = "cat ~/.hermes/secrets/mail/mail163.pass"
```

### 验证连通性

配置完成后，对每个账号执行检查命令确认可读可连：

```bash
himalaya --account qq_example account check
himalaya --account qq_example mailbox list
```

---

## 三、常见避坑清单

1. **Himalaya v2 与 v1 语法差异**：
   - 网上很多旧教程写 `himalaya folder list`，v2 已改为 **`himalaya mailbox list`**。
   - 指定文件夹参数是 `-m <文件夹名>`（如 `-m INBOX`），而不是 `--folder`。
   - 关键词搜索在 v2 是独立子命令 **`himalaya envelope search <query>`**。部分国内企业邮箱或老旧 IMAP 服务端对服务端 `SEARCH` 支持不稳定，拉回最近 N 封信封在本地过滤往往更稳。
2. **授权码识别防错**：
   - 如果授权码是通过截图发给 Agent 识别的，注意 `0/O`、`1/l/I`、`Z/2` 等易混字符；一次认证失败先复查字符，避免反复试错触发邮箱风控锁定。
3. **网易系 163/126/Yeah 常见限制**：
   - 开启 IMAP 后，部分账号在客户端里若遇到 `Unsafe Login` 提示，需要检查邮箱安全设置或客户端标识，确认服务商已允许标准 IMAP/SMTP 协议访问。
