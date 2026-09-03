# 脱敏与发布边界

本项目的发布内容只描述通用的 profile 切换机制。真实运行环境与 Git 仓库严格分离。

发布包不得包含：

- `auth.json`、API key、token、密码、私钥或任何认证材料；
- 真实内网地址、真实 provider 域名、端口、机器名或可推断基础设施的信息；
- `~/.codex/config.toml`、`~/.codex/backups/*`、日志、数据库、会话和 shell 快照；
- 含有真实值的压缩包、测试 fixture 或示例命令。

仓库中的 `config.toml` 示例使用 `example.invalid`，`auth.json.example` 只使用
`REDACTED_API_KEY` 占位符。运行时 profile 应在目标机本地创建，并设置：

```text
profile directory: 0700
config.toml:       0600
auth.json:         0600
```

如果密钥已经出现在日志、聊天记录、命令历史或 Git 中，应立即撤销并重新签发；不要
尝试通过后续提交“覆盖”历史中的秘密。
