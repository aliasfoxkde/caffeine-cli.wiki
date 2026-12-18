# Getting started

## Rust prototype

Requirements: a recent stable Rust toolchain with Cargo. Build a release executable:

```sh
cargo build --release --locked
./target/release/caffeine --version
./target/release/caffeine pipe --check
```

Native Rust currently supports version reporting, bounded help, launch validation and `pipe --check`. Bare startup and unported commands use the installed `a0lite` compatibility runtime. That runtime provides agent, provider and terminal behavior, but it is still Python rather than Rust parity.

For isolated development, keep state in a temporary home:

```sh
mkdir -p tmp/rs-home
HOME="$PWD/tmp/user-home" CAFFEINE_HOME="$PWD/tmp/rs-home" \
  ./target/release/caffeine pipe --check
```

The Python reference remains runnable with `uv run python -m a0lite`. For tests, run `uv run python -m unittest discover -t . tests`. Rust tests and lint run through the [backend-fixed Harness](https://github.com/aliasfoxkde/caffeine-cli/blob/main/AGENTS.md#verification).

## Amortyx

`bin/a0lite-amortyx` launches the Python reference. `bin/caffeine-amortyx` preselects the Amortyx provider/model and starts the installed A0 Lite compatibility runtime until native provider calls are ported. Compatibility sessions use A0 Lite's provider configuration and chat store. See [Stack integrations](Stack-Integrations).

## Install status

The [official Linux x86_64 release](https://github.com/aliasfoxkde/caffeine-cli/releases/tag/v0.1.0.abdbd4b561af1f859c57e0b744519a6e6977a5e5) is a prototype. Select the newest `v0.1.0.<commit-hash>` release. Bare startup and unported commands require the installed `a0lite` executable and use its provider configuration and chat store. Releases include `caffeine-linux-x86_64`, `caffeine-amortyx`, and `SHA256SUMS`:

```sh
gh release download TAG --repo aliasfoxkde/caffeine-cli
sha256sum --check SHA256SUMS
install -m 0755 caffeine-linux-x86_64 ~/.local/bin/caffeine
install -m 0755 caffeine-amortyx ~/.local/bin/caffeine-amortyx
```

Native Rust state uses `$HOME/.caffeine-cli`; the Amortyx wrapper selects `$HOME/.caffeine-amortyx` for the native path. Compatibility sessions still use A0 Lite's store. Neither launcher replaces the `a0lite` or `a0` executable.
