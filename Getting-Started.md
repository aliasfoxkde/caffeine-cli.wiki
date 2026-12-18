# Getting started

## Rust prototype

Requirements: a recent stable Rust toolchain with Cargo. Build a release executable:

```sh
cargo build --release --locked
./target/release/caffeine --version
./target/release/caffeine pipe --check
```

Native Rust currently supports version reporting, bounded help, launch validation, `models [--json]` for configured OpenAI-compatible providers, and `pipe --check`. Bare startup and unported commands use the installed `a0lite` compatibility runtime. Agent and terminal behavior still runs in Python rather than Rust.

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

The [current official Linux x86_64 release](https://github.com/aliasfoxkde/caffeine-cli/releases/tag/v0.1.0.11be3d634694b44e84ee61de2563932368031bd5) is a prototype. Select the newest `v0.1.0.<commit-hash>` release. Bare startup and unported commands require the installed `a0lite` executable and use its provider configuration and chat store. Releases include `caffeine-linux-x86_64`, `caffeine-amortyx`, and `SHA256SUMS`:

```sh
gh release download TAG --repo aliasfoxkde/caffeine-cli
sha256sum --check SHA256SUMS
install -m 0755 caffeine-linux-x86_64 ~/.local/bin/caffeine
install -m 0755 caffeine-amortyx ~/.local/bin/caffeine-amortyx
```

Native Rust state uses `$HOME/.caffeine-cli`; `caffeine-amortyx` uses `$HOME/.caffeine-amortyx`. The Amortyx wrapper's bare agent session uses the credential-aware `a0lite-amortyx` compatibility launcher and Python's store. Neither launcher replaces `a0lite` or `a0`.
