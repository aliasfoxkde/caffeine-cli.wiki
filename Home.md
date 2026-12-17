# Caffeine-cli

Caffeine-cli is an AI-first native runtime in development. The original A0 Lite Python code is retained only as the behavioral reference. The goal is one secure runtime for agents and automation, with CLI, API, MCP, ACP and GUI clients.

> **Status:** early Rust prototype. The executable reports its version, shows concise text/JSON help, validates launch options and checks the pipe transport. Startup loads trusted config and launch overrides, but no command consumes those settings yet. It does not run agent turns or execute plugins. The Linux binary is published for local testing; use the Python reference for normal agent work.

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
