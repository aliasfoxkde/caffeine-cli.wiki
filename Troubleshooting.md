# Troubleshooting

## `caffeine` command is missing

Download the Linux x86_64 binary, `caffeine-amortyx` wrapper and checksums from the [GitHub releases page](https://github.com/aliasfoxkde/caffeine-cli/releases). Verify assets with `sha256sum --check SHA256SUMS`, then install the commands under `~/.local/bin`. The `a0lite` and `a0` commands belong to the separate Python reference install.

## Command says support is in progress

Native Rust currently handles `--version`, bounded help, launch validation and `pipe --check`. Bare `caffeine` opens an interactive session through installed `a0lite`; unported commands are forwarded there. `caffeine-amortyx` uses `a0lite-amortyx` to load its configured credentials. Agent turns still run in Python, not Rust. MCP, ACP and native tools remain incomplete.

## Config appears ignored

Rust loads trusted config roots and launch overrides at startup, but current commands do not consume settings. Isolated chat settings and persistence are not implemented.

## Amortyx or OpenCodifier is unavailable

Rust does not yet call either service. The Amortyx compatibility launcher can make a real request through the Python reference. Verify the service and model with its documented health/models interface; a successful health probe does not prove a model request works. Never paste API keys into issues or logs.

## Report a reproducible bug

Include OS/architecture, toolchain version, command, isolated fixture, expected and actual output, exit code, and whether the Python reference reproduces it. Remove secrets, personal paths and prompt contents first. Open an issue in the [Caffeine-cli tracker](https://github.com/aliasfoxkde/caffeine-cli/issues).
