# codex-pair

安全切换 Codex 的 provider 配置。每个 profile 都是一个完整的
`config.toml` + `auth.json` 成对目录；切换前会把当前成对文件保存到私有备份目录。

仓库只包含脚本、文档和占位示例，不包含真实 provider URL、API key、token、密码、
本机路径或 Codex 会话数据。

## 安装

```bash
git clone https://github.com/weiyangzen/codex-pair.git
install -m 700 scripts/codex-pair ~/.local/bin/codex-pair
```

准备 profile：

```text
~/.codex/pair-profiles/<name>/config.toml
~/.codex/pair-profiles/<name>/auth.json
```

`auth.json` 只允许包含本地密钥，例如：

```json
{"OPENAI_API_KEY":"..."}
```

可以用隐藏输入写入密钥，避免把密钥放进 shell history：

```bash
codex-pair set-key primary
```

也可以通过环境变量改变目录：

```bash
export CODEX_PAIR_PROFILES="$HOME/.config/codex-pair/profiles"
export CODEX_PAIR_BACKUP_ROOT="$HOME/.config/codex-pair/backups"
```

## 使用

```bash
codex-pair list
codex-pair status
codex-pair switch primary
codex-pair switch backup
codex-pair switch vendor-c
```

`list` 只显示 profile 名称、就绪状态、provider 和配置中的 base URL，永远不会显示
`auth.json` 的值。`switch` 使用临时目录完成替换，并将当前 `config.toml` 与
`auth.json` 以 `0600` 权限备份。

## Profile 约定

profile 名称只能包含字母、数字、`.`、`_` 和 `-`，从而避免路径穿越。每个 profile
必须同时拥有非空 `config.toml` 和包含非空 `OPENAI_API_KEY` 的 `auth.json`；两者必须
来自同一个 provider 配对。

`examples/` 提供脱敏模板。请通过私有配置管理、交互式 `set-key` 或目标机已有的
密钥文件生成真实 profile，绝不要把真实凭据提交到 Git。

## 安全检查清单

- 提交前运行 `git diff --check`，并搜索 `OPENAI_API_KEY`、内网 IP、token 和密码。
- 将 profile 目录与备份目录权限设为 `0700`，其中的配置和密钥文件设为 `0600`。
- 不要把真实 `auth.json` 放进仓库、压缩包、issue、日志或 shell 参数。
- 切换后用非敏感的健康请求或最小 Codex 请求验证 endpoint 和凭据。

详见 [docs/REDACTION.md](docs/REDACTION.md)。

## License

**MIT + No Claude (`MITNC-1.0`, `LicenseRef-MITNC-1.0`)** — see [`LICENSE`](LICENSE). Excludes Anthropic, PBC, Claude, Claude Code, and associated crawlers/proxies.
