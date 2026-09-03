---
name: codex-pair
description: Safely list and switch operator-managed Codex provider profiles stored as config.toml/auth.json pairs.
---

# Codex Pair

Use this skill when the user asks to inspect or switch one of the local Codex
provider profiles. The executable is `scripts/codex-pair` (or
`~/.local/bin/codex-pair` after installation).

## Commands

```bash
codex-pair list
codex-pair status
codex-pair switch <profile>
codex-pair set-key <profile>
```

`list` reports profile names, readiness, provider names and base URLs without
printing authentication values. `switch` refuses incomplete profiles, saves a
private snapshot of the current pair, and installs the selected pair with
0600 permissions. `set-key` reads the key interactively without accepting it
as a command-line argument.

## Profile contract

Each profile directory under `$CODEX_PAIR_PROFILES` must contain a matching
`config.toml` and `auth.json`. The latter should contain only a local
`OPENAI_API_KEY` value. Keep profiles and backup directories outside Git and
set their directory mode to 0700.

Never put real keys, tokens, passwords, routable endpoint addresses or machine
specific paths in this skill or in a repository. Use the templates under
`examples/` only as placeholders.
