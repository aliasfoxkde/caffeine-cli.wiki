# Getting started

## Rust prototype

Requirements: a recent stable Rust toolchain with Cargo. Build a release executable:

```sh
cargo build --release --locked
./target/release/caffeine --version
./target/release/caffeine pipe --check
```

The binary currently supports version reporting, launch validation and `pipe --check`. It is not yet an agent runtime. Do not point it at production chats or expect provider calls, terminal tools, or Python plugin execution.

For isolated development, keep state in a temporary home:

```sh
mkdir -p tmp/rs-home
HOME="$PWD/tmp/user-home" CAFFEINE_HOME="$PWD/tmp/rs-home" \
  ./target/release/caffeine pipe --check
```

The Python reference remains runnable with `uv run python -m a0lite`. For tests, run `uv run python -m unittest discover -t . tests`. Rust tests and lint run through the [backend-fixed Harness](https://github.com/aliasfoxkde/caffeine-cli/blob/main/AGENTS.md#verification).

## Amortyx

`bin/a0lite-amortyx` launches the Python reference and reads its local Amortyx credentials. `bin/caffeine-amortyx` sets an isolated Rust state home and preselects the Amortyx provider/model, but the Rust prototype cannot send provider requests yet. See [Stack integrations](Stack-Integrations).

## Install status

The first [Linux x86_64 prototype release](https://github.com/aliasfoxkde/caffeine-cli/releases/latest) is published as `caffeine-linux-x86_64` with `SHA256SUMS`. Verify and install it beside the Python reference:

```sh
gh release download --repo aliasfoxkde/caffeine-cli --pattern 'caffeine-linux-x86_64' --pattern 'SHA256SUMS'
sha256sum --check SHA256SUMS
install -m 0755 caffeine-linux-x86_64 ~/.local/bin/caffeine
```

The `caffeine` command uses `$HOME/.caffeine-cli`; `caffeine-amortyx` uses `$HOME/.caffeine-amortyx`. Neither changes `a0lite`, `a0`, or their data. The Amortyx wrapper is configuration only until provider transport is implemented.
