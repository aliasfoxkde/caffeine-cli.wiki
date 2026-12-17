# Getting started

## Rust prototype

Requirements: a recent stable Rust toolchain with Cargo. Build a release executable:

```sh
cargo build --release --locked
./target/release/caffeine-cli --version
./target/release/caffeine-cli pipe --check
```

The binary currently supports version reporting, launch validation and `pipe --check`. It is not yet an agent runtime. Do not point it at production chats or expect provider calls, terminal tools, or Python plugin execution.

For isolated development, keep state in a temporary home:

```sh
mkdir -p tmp/rs-home
HOME="$PWD/tmp/user-home" A0LITE_HOME="$PWD/tmp/rs-home" \
  ./target/release/caffeine-cli pipe --check
```

The Python reference remains runnable with `uv run python -m a0lite`. For tests, run `uv run python -m unittest discover -t . tests`. Rust tests and lint run through the [backend-fixed Harness](https://github.com/aliasfoxkde/caffeine-cli/blob/main/AGENTS.md#verification).

## Amortyx

The repository includes `bin/a0lite-amortyx`, a launcher for the installed Python `a0lite` command. It reads credentials from `~/.config/amortyx/claude-amortyx.env`; it does not configure the Rust prototype. See [Stack integrations](Stack-Integrations).

## Install status

No Caffeine-cli installer or release binaries are published yet. The existing `a0lite` and `a0` launchers belong to the Python reference. Parallel `caffeine-cli` and `caffeine-cli-amortyx` launchers are planned after the Rust runtime supports real agent work.
