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

The official Linux x86_64 prototype release is listed on the [releases page](https://github.com/aliasfoxkde/caffeine-cli/releases). Select the newest `v0.1.0.<commit-hash>` release. It is an official release of an incomplete prototype: version reporting, bounded help, launch validation and `pipe --check` work; agent turns, provider requests and terminal tools do not. Releases include `caffeine-linux-x86_64`, `caffeine-amortyx`, and `SHA256SUMS`:

```sh
gh release download TAG --repo aliasfoxkde/caffeine-cli
sha256sum --check SHA256SUMS
install -m 0755 caffeine-linux-x86_64 ~/.local/bin/caffeine
install -m 0755 caffeine-amortyx ~/.local/bin/caffeine-amortyx
```

The `caffeine` command uses `$HOME/.caffeine-cli`; `caffeine-amortyx` uses `$HOME/.caffeine-amortyx`. Neither changes `a0lite`, `a0`, or their data. The Amortyx wrapper is configuration only until provider transport is implemented.
