# Architecture and roadmap

## Target shape

One Rust runtime owns config, routing, policy, sessions, agent turns, tools, persistence, logs and plugin capabilities. CLI, local API, MCP, ACP, and GUI clients submit typed requests to it. Human rendering and AI/automation rendering are adapters; automation receives compact, bounded JSON or JSONL events instead of a terminal transcript dump.

The Python implementation remains the behavioral oracle until supported Rust paths pass differential tests. Keep prompts unchanged during the first port of each runtime path.

## Current milestone

The Linux prototype has native version/help, launch validation, `pipe --check`, and one-shot OpenAI-compatible model discovery. Bare agent startup still uses the installed Python runtime. The next tracked milestone is [one parity-verified native Rust agent turn](https://github.com/aliasfoxkde/caffeine-cli/issues/15), after config snapshot parity and the shared typed request/event contract.

## Migration sequence

1. Complete config parity: roots/trust and model-probe snapshot exist; isolated settings, persistence and safe writes remain.
2. Boot and command registry; aliases, help and errors.
3. Chat-completions provider, one agent turn and cancellation.
4. Persistent terminal tool, output limits and structured logs.
5. Chat persistence, resume, clear/new, compaction and recovery.
6. Sessions, JSONL pipe and ACP over the common request/event interface.
7. Local API/MCP, authentication and session authorization.
8. Dynamic script extensions, data-only plugins, legacy conversion and isolated capability workers.
9. OpenCodifier/Amortyx routing, automation mode, GUI and platform releases.

Each slice needs the Python source contract, isolated fixtures, unit and process-level tests, and matching stdout/stderr/exit/filesystem/protocol behavior before it is called parity.

## Performance contract

The current measured Rust advantage is only for `pipe --check`, a no-model health command. It is not evidence for agent turns. The target is at least 10x faster on measurable local dispatch, routing and serialization paths, lower idle memory and faster ready time, with no task-quality or reliability regression. Report model/network wait separately; zero latency is not a meaningful measurable target.

Benchmark with the same tasks, model/provider, prompts, limits and grading. Pair and alternate Python/Rust runs. Report first-ready, p50/p95, peak RSS, tokens, tool calls, task score, binary size and runtime dependencies. Keep local orchestration, remote inference and concurrent throughput as separate measurements.

See the [quality plan](https://github.com/aliasfoxkde/caffeine-cli/blob/main/docs/QUALITY_PLAN.md) for current gates and status.
