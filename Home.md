# Caffeine-cli

Caffeine-cli is an AI-first native runtime in development. The original A0 Lite Python code is retained only as the behavioral reference. The goal is one secure runtime for agents and automation, with CLI, API, MCP, ACP and GUI clients.

> **Status:** early Rust prototype. Native commands are version, bounded help, launch validation, `models [--json]` for an OpenAI-compatible provider configured in Caffeine state, and `pipe --check`. Bare startup and unported commands run through the installed Python compatibility runtime. Native Rust agent turns, terminal execution, and plugin execution are not implemented. Use the Python reference when you need native parity with current A0 Lite behavior.

## Start here

- [Getting started](Getting-Started) — build and run both implementations safely.
- [Usage reference](Usage-Reference) — current Rust commands and the Python command set.
- [Configuration](Configuration) — config roots, precedence and secrets.
- [Architecture and roadmap](Architecture-and-Roadmap) — migration phases and parity gates.

## Reference

- [Automation API and MCP](Automation-API-and-MCP)
- [Extensions and plugins](Extensions-and-Plugins)
- [Amortyx and OpenCodifier](Stack-Integrations)
- [Security](Security)
- [Benchmarks](Benchmarks)
- [Platforms and releases](Platforms-and-Releases)
- [Troubleshooting](Troubleshooting)

## Project links

- [Source repository](https://github.com/aliasfoxkde/caffeine-cli)
- [Quality and delivery plan](https://github.com/aliasfoxkde/caffeine-cli/blob/main/docs/QUALITY_PLAN.md)
- [Rust plugin contract](https://github.com/aliasfoxkde/caffeine-cli/blob/main/src/PLUGIN_CONTRACT.md)
- [Stack adapter design](https://github.com/aliasfoxkde/caffeine-cli/blob/main/src/STACK_ADAPTERS.md)

Rust is not a drop-in replacement yet. The Python reference, current measurements and planned work are kept separate throughout this Wiki.
