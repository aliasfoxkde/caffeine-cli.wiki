# Stack integrations

All integrations are proposed until they are connected to the Caffeine-cli runtime and exercised end to end.

## Amortyx

Amortyx is the optional OpenAI-compatible router and optimization backend. Caffeine-cli will use its normal configured chat-completions route; it must also support a direct provider when Amortyx is unavailable. Credentials stay in the configured secret source and must never appear in logs or issue reports.

The checkout has two launchers: `a0lite-amortyx` for the Python reference and `caffeine-amortyx` for the Rust preview. The latter isolates state and preselects the Amortyx config, but Rust provider requests are not implemented or live-verified.

## OpenCodifier

OpenCodifier is the structured decision engine, not a chat model. The planned routing flow is:

1. Apply validated local policy when it is sufficient.
2. Use OpenCodifier for an optional schema-bounded routing/classification decision.
3. On `verify`, `abstain`, invalid schema or unavailable service, follow the configured fallback to the model or caller.
4. Never treat a decision result as authorization for a side effect.

The local OpenCodifier project documents CLI, HTTP, MCP and WASM interfaces. Caffeine-cli has no adapter yet.

## `llm.asm`

`llm.asm` is an optional local inference backend behind the OpenAI-compatible provider interface. Keeping it behind HTTP avoids binding Caffeine-cli to one architecture, GPU, assembly engine or model family. Do not download weights or start a GPU service automatically. Probe the actual model and feature set before routing work.

The current `llm.asm` documentation describes an x86-64 Linux engine and an OpenAI-compatible server adapter; broad platform and Qwen4 support are not implied. Benchmark time-to-first-token, decode speed, quality, memory, power and fallback separately.

## Route observability

Record the selected route, reason code, elapsed time, fallback and cache result. Cache only pure decisions with keys that include schema, policy, input and plugin versions. Keep prompts, secrets and hidden reasoning out of logs by default.
