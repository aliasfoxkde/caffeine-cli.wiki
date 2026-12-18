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

Native state defaults to `$HOME/.caffeine-cli` (`$HOME/.caffeine-amortyx` for the Amortyx wrapper), with `CAFFEINE_HOME` as an override. `caffeine models [--json]` loads trusted config roots, applies launch-only `--config`, merges `.env`, then overlays inherited process environment, and resolves the selected provider's URL, key, and headers. This only powers the model-list command; provider selection, saving/forgetting settings, isolated-chat layers and secret-file writes are not ported. Bare agent startup continues through the Python compatibility runtime and its A0 Lite state.

## Safe local tests

```sh
test_home="$(mktemp -d)"
HOME="$test_home/user" A0LITE_HOME="$test_home/state" \
  uv run python -m a0lite pipe --check
rm -rf "$test_home"
```

For automated tests, prefer the repository's isolated temporary-home fixtures. Never copy the real `~/.a0lite/.env` into tests or print secret values.
