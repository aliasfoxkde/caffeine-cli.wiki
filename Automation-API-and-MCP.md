# Automation API and MCP

## Goal

AI systems should control Caffeine-cli through the same runtime used by the CLI. The planned interfaces are:

- CLI for shell automation and agent tool calls.
- MCP stdio for local tool clients.
- A local HTTP API for GUI and automation clients.
- Authenticated remote access only when transport, identity, session authorization and capability policy are implemented.

## Contract requirements

- Typed request and event schemas with explicit protocol versions.
- Stable request, turn and session IDs; bounded payloads, event queues and output.
- JSON/JSONL responses with status, errors, usage and cancellation state. Keep protocol stdout free of logs.
- Idempotency keys for retried side effects; dry-run for actions that modify state.
- Tool calls pass through one authorization and audit path. Deny capabilities unless explicitly granted.
- MCP and HTTP expose the same command/runtime operations. They must not bypass project trust or plugin grants.
- Logs redact secrets and hidden reasoning. Return compact deltas and indexed summaries when requested instead of dumping full history.

## Current status

The Rust binary does not yet expose a general API or MCP server. It supports `--version`, launch argument parsing, and `pipe --check`. The Python A0 Lite reference includes ACP and a JSONL pipe plugin, but there is no Caffeine-cli backend service to control yet.

Do not expose an unauthenticated remote listener. A loopback service also needs origin/host checks, bounded requests, private session ownership and safe shutdown before it is suitable for a GUI.

## First verification fixtures

Use a local stub runtime to verify initialize/discovery, tool schemas, valid and invalid calls, cancellation, large/malformed frames, stdout purity, stable errors, authentication failure and session isolation. Compare each shared operation with the CLI result. See the [MCP specification](https://modelcontextprotocol.io/specification/) and [quality plan](https://github.com/aliasfoxkde/caffeine-cli/blob/main/docs/QUALITY_PLAN.md).
