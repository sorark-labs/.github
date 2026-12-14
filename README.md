# SORARK Labs

**Static analysis, State Archival verification, and SEP-0048 WASM upgrade-compatibility tooling for Stellar Soroban smart contracts.**

[![Crates.io](https://img.shields.io/crates/v/sorark-cli.svg)](https://crates.io/crates/sorark-cli)
[![Release v0.4.0](https://img.shields.io/github/v/release/sorark-labs/sorark?label=Release&color=brightgreen)](https://github.com/sorark-labs/sorark/releases/tag/v0.4.0)
[![Drips Stellar Wave](https://img.shields.io/badge/Drips_Wave-Stellar_Ecosystem-7047EB.svg)](https://www.drips.network/wave/stellar)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-green.svg)](https://github.com/sorark-labs/sorark/blob/main/LICENSE)

---

### What We Build

[**`sorark`**](https://github.com/sorark-labs/sorark) is a pure-Rust (`Edition 2024`, `#![forbid(unsafe_code)]`) security and compatibility analyzer purpose-built for **Stellar Soroban**. It models Soroban's consensus-enforced **Three-Tier State Archival** (`Instance`, `Persistent`, `Temporary`), **64 KiB ledger entry ceilings**, **SEP-0041 Token Interface conformance**, and **`stellar-xdr` v30 (`ScVal` / `ScMap` / `ScVec` / `ScSpecEntry`)** binary serialization across both Rust source code and compiled `.wasm` binaries.

### Quick Install

```bash
cargo install sorark-cli
sorark lint ./contracts/my-vault
sorark diff --old-rev main --new-rev HEAD
```

### Key Capabilities

| Area | Highlights |
| :--- | :--- |
| **State Archival & Storage Safety** | Detects 64 KiB `instance()` storage bombs (`ARK-STOR-001`), missing `extend_ttl` (`ARK-STOR-002`), critical keys in ephemeral `temporary()` storage (`ARK-STOR-003`), host-trapping TTL bounds (`ARK-STOR-004`), redundant `has`+`get` lookups (`ARK-STOR-005`), loop storage accesses (`ARK-STOR-006`), invalid `Symbol` literals (`ARK-STOR-007`), and exact XDR byte footprints (`ARK-FOOT-001`). |
| **In-Place WASM Upgrade Safety** | Diffs `v1` vs. `v2` contracts (`.rs`, `.wasm`, or Git revisions) for `ScMap` struct layout breaks (`ARK-DIFF-001`), `DataKey` union shifts (`ARK-DIFF-002`), entrypoint ABI breakages (`ARK-DIFF-003`), `#[contracterror]` code shifts (`ARK-DIFF-004`), protocol regressions (`ARK-DIFF-005`), `#[contractevent]` schema changes (`ARK-DIFF-006`), and `__constructor` migration traps (`ARK-UPG-003`). |
| **Standards & CI Integration** | Verifies **SEP-41 Token Interface** conformance (`--sep41`), emits **SARIF v2.1.0**, **GitHub Actions annotations** (`--format github`), **Markdown**, **JSON**, and `--suggest-patch` unified diffs, plus a turnkey composite GitHub Action (`uses: sorark-labs/sorark@v0.4.0`). |

### Contributing & Stellar Wave

We welcome open-source Rust and Stellar Soroban contributors and actively participate in the **[Drips Stellar Wave Program](https://www.drips.network/wave/stellar)**:

- Browse [**Open Issues**](https://github.com/sorark-labs/sorark/issues) (`v0.5.0` milestone)
- Read [**`CONTRIBUTING.md`**](https://github.com/sorark-labs/sorark/blob/main/CONTRIBUTING.md) & [**`docs/ARCHITECTURE.md`**](https://github.com/sorark-labs/sorark/blob/main/docs/ARCHITECTURE.md)
- Check our [**`ROADMAP.md`**](https://github.com/sorark-labs/sorark/blob/main/ROADMAP.md) (`v0.5.0` – `v1.0.0`) & [**Ecosystem Benchmarks**](https://github.com/sorark-labs/sorark/blob/main/docs/BENCHMARKS.md)
