# Troubleshooting

## `caffeine-cli` command is missing

No Caffeine-cli installer is published yet. Build the current prototype with `cargo build --release --locked` and run `target/release/caffeine-cli`. The current `a0lite` command belongs to the separate Python reference install.

## Command says support is in progress

The native executable currently handles `--version`, launch validation and `pipe --check`. It does not yet run provider requests, tools, chat persistence, MCP or ACP. Use the Python reference for agent work while the Rust parity plan is active.

## Config appears ignored

Config roots, JSON merging and `.env` parsing exist as library primitives but are not wired into Rust startup yet. Rust launch flags are parsed but isolated settings and persistence are not complete.

## Amortyx or OpenCodifier is unavailable

Neither service is currently called by Rust. Verify the service and model with its own documented health/models interface; a successful health probe does not prove a model request works. Never paste API keys into issues or logs.

## Report a reproducible bug

Include OS/architecture, toolchain version, command, isolated fixture, expected and actual output, exit code, and whether the Python reference reproduces it. Remove secrets, personal paths and prompt contents first. Open an issue in the [Caffeine-cli tracker](https://github.com/aliasfoxkde/caffeine-cli/issues).
