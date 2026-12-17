# Usage reference

## Rust commands implemented today

| Invocation | Result |
|---|---|
| `caffeine-cli --version` | Prints the Rust package version. |
| `caffeine-cli pipe --check` | Prints `a0lite pipe 1`; no model or session starts. |
| `caffeine-cli --config='{"model":"…"}' <command>` | Parses a JSON object before the command. Most commands are not implemented yet. |
| `caffeine-cli --isolated <command>` | Parses the isolated launch flag; isolated chat behavior is not implemented yet. |
| `caffeine-cli --session=<id> <command>` | Parses a session target; session forwarding is not implemented yet. |

Unsupported Rust commands exit with status 2 and an in-progress message. Malformed launch flags exit nonzero and report an error on stderr.

## Python reference

Use the Python implementation for agent work:

```sh
uv run python -m a0lite help
uv run python -m a0lite model
uv run python -m a0lite pipe --check
```

The Python command set includes provider/model and parameter configuration, terminal-backed agent turns, chats, sessions, ACP, plugins, and project trust. Run `help` for the live command list; command availability can depend on trusted project config and enabled plugins.

## Launch flags

- `--config='{"key":"value"}'` merges JSON launch settings. In Rust, parsing is implemented; the setting layer is still being completed.
- `--isolated` requests per-chat settings. Rust currently parses the flag only.
- `--session=<id>` targets a running session. Rust currently parses the target only.
- Put launch flags before the command, as in the Python contract. Do not pass launch overrides when forwarding into a running session.

See [Configuration](Configuration) for root precedence and [Automation API and MCP](Automation-API-and-MCP) for planned machine interfaces.
