# Troubleshooting

## `caffeine` command is missing

Download the Linux x86_64 binary, `caffeine-amortyx` wrapper and checksums from the [GitHub releases page](https://github.com/aliasfoxkde/caffeine-cli/releases). Verify assets with `sha256sum --check SHA256SUMS`, then install the commands under `~/.local/bin`. The `a0lite` and `a0` commands belong to the separate Python reference install.

## Command says support is in progress

Native Rust handles `--version`, bounded help, launch validation, `models [--json]` for configured OpenAI-compatible providers, and `pipe --check`. Bare `caffeine` opens an interactive session through installed `a0lite`; unported commands are forwarded there. `caffeine-amortyx` uses `a0lite-amortyx` for agent work and credential loading. Native agent turns, MCP, ACP and terminal tools remain incomplete.

## Config appears ignored

`caffeine models` reads trusted config roots below `CAFFEINE_HOME`, including `.env`; inherited process variables take precedence. Other native config consumers and isolated-chat persistence are not implemented. Agent compatibility sessions use A0 Lite's config instead.

## Amortyx or OpenCodifier is unavailable

`caffeine models` calls the configured OpenAI-compatible provider's `/models` endpoint. This is not an agent turn. The Amortyx compatibility launcher handles agent requests through the Python reference. Verify service health and an actual request separately; never paste API keys into issues or logs.

## Report a reproducible bug

Include OS/architecture, toolchain version, command, isolated fixture, expected and actual output, exit code, and whether the Python reference reproduces it. Remove secrets, personal paths and prompt contents first. Open an issue in the [Caffeine-cli tracker](https://github.com/aliasfoxkde/caffeine-cli/issues).
