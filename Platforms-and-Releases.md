# Platforms and releases

## Current status

The current [official Linux x86_64 prototype release](https://github.com/aliasfoxkde/caffeine-cli/releases/tag/v0.1.0.50cc7b36dd96fff75ed2f413a4ad81f8f44b986d) includes a standalone binary, Amortyx config wrapper, and SHA-256 checksums. It has been downloaded, verified, installed beside Python A0 Lite, and smoke-tested from another project. It adds compact `caffeine help --json`; it is not a feature-complete agent runtime. The official release status identifies the published artifact and does not claim feature parity.

## Target classes

| Target | Planned delivery | Capability boundary |
|---|---|---|
| Linux x86_64 | Official prototype release published | Currently version, bounded help, launch validation and pipe health only; not agent or terminal parity. |
| Linux aarch64 | Standalone CLI/service binary planned | Local process and terminal after target-specific parity and security tests. |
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

Example: `v0.1.0.13d0fa7970b2a0aa16d7f7924952d32848281558`. The full commit hash identifies the exact source while Cargo retains valid package metadata.

Each release should include concise categorized notes, supported-target artifacts, SHA-256 checksums, build/toolchain metadata and provenance. Do not publish a target without its tests. Python reference packaging remains separate from Caffeine-cli releases.

## Parallel local install

The local preview commands are `caffeine` and `caffeine-amortyx`. They install beside the existing `a0lite`/`a0` commands and use separate state homes. The Amortyx wrapper only preselects config; provider transport is not implemented. No general installer is published yet; keep the old install and its data untouched during previews.
