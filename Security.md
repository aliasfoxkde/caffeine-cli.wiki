# Security

## Current boundary

The Rust prototype does not execute tools or plugins and does not expose a network listener. Its manifest discovery is read-only. Do not infer runtime isolation from manifest parsing.

## Required defaults

- Project config, instructions and plugins are trusted only after an explicit project trust decision.
- Plugin enablement and capability grants are separate. Downloading or enabling a plugin does not grant shell, network, filesystem or secret access.
- Bind plugin approvals to immutable source hashes. Reject changed content until reviewed again.
- Keep data-only configuration free of expression evaluation and shell interpolation.
- Run code extensions in restricted workers with no inherited secrets, bounded messages/time/memory and only brokered capabilities. Refuse execution when isolation cannot be enforced.
- Remote API access is disabled until authentication, session ownership, authorization, origin/host checks, request limits and audit behavior pass tests.
- MCP/API stdout and protocol frames remain separate from diagnostics. Redact credentials, prompt content and hidden reasoning from default logs.
- Provider routes and model weights are configured explicitly; do not download models or start GPU services automatically.

## Plugin migration

Rust currently parses and discovers JSON manifests only. A bounded script language is being evaluated for pure-data extension hooks; code with I/O must use the worker boundary. Static Python conversion must never import or execute plugin source and must report every unsupported hook.

See the [plugin contract](https://github.com/aliasfoxkde/caffeine-cli/blob/main/src/PLUGIN_CONTRACT.md) and [quality plan](https://github.com/aliasfoxkde/caffeine-cli/blob/main/docs/QUALITY_PLAN.md).
