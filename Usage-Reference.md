# Usage reference

## Rust commands implemented today

| Invocation | Result |
|---|---|
| `caffeine --version` or `caffeine --help` | Prints version or concise supported-command help. |
| `caffeine help --json` | Prints bounded JSON with implemented commands and parsed-only options. |
| `caffeine pipe --check` | Prints `a0lite pipe 1`; no model or session starts. |
| `caffeine --config='{"model":"…"}' <command>` | Loads a JSON override before the command. No current command consumes settings. |
| `caffeine --isolated <command>` | Parses the isolated launch flag; isolated chat behavior is not implemented yet. |
| `caffeine --session=<id> <command>` | Parses a session target; session forwarding is not implemented yet. |

The Rust binary implements the listed native commands plus launch-option validation. Bare `caffeine` starts the installed Python compatibility runtime with isolated chat settings. Unsupported commands are forwarded to that runtime. `caffeine-amortyx` uses the credential-aware Python launcher; provider and agent processing are not native Rust yet.

## Python reference

Use the Python implementation for agent work:

```sh
uv run python -m a0lite help
uv run python -m a0lite model
uv run python -m a0lite pipe --check
```

The Python command set includes provider/model and parameter configuration, terminal-backed agent turns, chats, sessions, ACP, plugins, and project trust. Run `help` for the live command list; command availability can depend on trusted project config and enabled plugins.

## Launch flags

- `--config='{"key":"value"}'` merges JSON launch settings. Rust loads trusted roots and applies the process-local override, but no implemented command consumes the setting yet.
- `--isolated` requests per-chat settings. Rust currently parses the flag only.
- `--session=<id>` targets a running session. Rust currently parses the target only.
- Put launch flags before the command, as in the Python contract. Do not pass launch overrides when forwarding into a running session.

See [Configuration](Configuration) for root precedence and [Automation API and MCP](Automation-API-and-MCP) for planned machine interfaces.
