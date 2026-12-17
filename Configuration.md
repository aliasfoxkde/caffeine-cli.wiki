# Configuration

The Python reference discovers config roots from the working directory toward `/`. Roots are ordered closest first; nearer JSON keys and `.env` entries override farther ones. Project `.a0lite`, `AGENTS.md`, and project skills are used only when that directory is trusted.

## Root order

For each directory from the current working directory upward:

1. Its personal root under `$A0LITE_HOME/config/<absolute-directory-path>/.a0lite`.
2. Its shared `<directory>/.a0lite` root when the directory is trusted.

The global personal root is `$A0LITE_HOME/config/.a0lite`. The installation root is last. The exact Python contract is in [`a0lite/core/paths.py`](https://github.com/aliasfoxkde/caffeine-cli/blob/main/a0lite/core/paths.py) and the root [`AGENTS.md`](https://github.com/aliasfoxkde/caffeine-cli/blob/main/AGENTS.md#config-hierarchy).

## Settings and secrets

- `config.json` files merge recursively when both values are objects; otherwise the closer value replaces the earlier value.
- `.env` files merge by variable name. A variable already present in the process environment wins when Python loads them.
- A setting such as `"key":"$API_KEY"` resolves from the environment.
- Keep secrets in `.env`; never commit credentials or copy them into benchmark fixtures.
- Process settings are snapshots. Changes from another process take effect after restart or `/reload`.
- `--config='{"model":"…"}'` adds a launch-only layer. `--isolated` directs settings and secrets to the chat's private folder in Python.

## Rust status

Rust currently discovers config roots and reads/merges JSON and `.env` values. Config saving, forgetting, process environment precedence, isolated chat layers, exact secret file permissions, and startup wiring are still in progress. Rust config tests use temporary homes; do not use the Rust prototype with live settings yet.

## Safe local tests

```sh
test_home="$(mktemp -d)"
HOME="$test_home/user" A0LITE_HOME="$test_home/state" \
  uv run python -m a0lite pipe --check
rm -rf "$test_home"
```

For automated tests, prefer the repository's isolated temporary-home fixtures. Never copy the real `~/.a0lite/.env` into tests or print secret values.
