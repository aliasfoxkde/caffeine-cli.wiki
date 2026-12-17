# Platforms and releases

## Current status

There are no Caffeine-cli release binaries yet. The Rust prototype has not been validated outside the current Linux development environment.

## Target classes

| Target | Planned delivery | Capability boundary |
|---|---|---|
| Linux x86_64/aarch64 | Standalone CLI/service binary | Local process and terminal after target-specific parity and security tests. |
| macOS x86_64/Apple Silicon | Standalone CLI/service binary | Native process, terminal, signing and packaging tests required. |
| Windows x86_64/arm64 | Standalone CLI/service binary | Native process, terminal, path, interruption and packaging tests required. |
| iOS/Android | Native client to authenticated Caffeine service | Mobile clients do not claim unrestricted local shell execution. |
| Browser/WASM | Web client and pure shared logic where supported | Browser restrictions require service-side terminal/tool execution and explicit auth. |

Targets are not supported because they compile. Build, test, package and exercise each target before listing it as available.

## Version and tag format

Cargo package versions remain valid three-part SemVer, such as `0.1.0`. Git release tags use:

```text
v<major>.<minor>.<patch>.<commit-hash>
```

Example: `v0.1.0.1a2b3c4d`. The tag identifies the exact source while Cargo retains valid package metadata.

Each release should include concise categorized notes, supported-target artifacts, SHA-256 checksums, build/toolchain metadata and provenance. Do not publish a target without its tests. Python reference packaging remains separate from Caffeine-cli releases.

## Parallel local install

The planned launchers are `caffeine-cli` and `caffeine-cli-amortyx`. They must install beside the existing `a0lite`/`a0` commands and use a separate state home. No installer is published yet; keep the old install and its data untouched during previews.
