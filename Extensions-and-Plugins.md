# Extensions and plugins

## Python reference

Python extensions and plugins load at startup and register hooks. Plugins can run Python code, so installing a third-party plugin grants code execution under the user's account. Trust project config before loading it.

## Rust status

Rust reads bounded `plugin.json` manifests from trusted roots, applies nearest-root precedence and enable switches, rejects symlink entries and preserves unknown metadata. It does not execute plugin code, install plugins, grant capabilities or convert Python extensions.

## Planned native model

- Data-only config and formatting rules are the default: no shell interpolation or arbitrary templates.
- A small embedded script language is being evaluated for dynamic hooks that must not require recompilation. Candidate hooks receive explicit JSON inputs and have no ambient filesystem, process or network access. Bound source size, operations, call depth and data size; bind approval to source hashes.
- Plugins requiring shell, filesystem or network access use a separate worker and explicit capability broker. Keep secrets out of workers. Refuse execution where the OS cannot enforce the requested isolation.
- Convert Python plugins statically. Never import or execute source during conversion; list unsupported hooks in a report. Any temporary legacy sidecar needs separate approval and the same isolation boundary.

Rhai is a candidate, not yet selected or implemented. Its own documentation describes operation limits and a sandboxed engine, but host-registered functions define what a script can actually do. See the [plugin contract](https://github.com/aliasfoxkde/caffeine-cli/blob/main/src/PLUGIN_CONTRACT.md).

## Review before install

Verify source and immutable revision, inspect requested capabilities, scan the exact content, and grant only the capabilities needed. An installed plugin cannot approve itself or expand its permissions.
