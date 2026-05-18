# polar-bear-hft-crypto Wiki

> **Polar Bear Systems** · Technology Lead · [Murtaza Ali Imtiaz](https://github.com/murtazaai) · July 2019 – present
> Proprietary software - see [LICENSE](https://github.com/murtazaai/polar-bear-rig-hft/blob/main/LICENSE)

[![Rust](https://img.shields.io/badge/rust-1.85.0+-orange)](https://www.rust-lang.org/)
[![Edition](https://img.shields.io/badge/Edition-2024-blue)](https://doc.rust-lang.org/edition-guide/)
[![rig-core](https://img.shields.io/badge/rig--core-0.36+-purple)](https://rig.rs)
[![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF)](https://solana.com)
[![License: PBS](https://img.shields.io/badge/license-PBS-blue)](https://github.com/murtazaai/polar-bear-rig-onchain/blob/main/LICENSE-PBS)

> **Cryptographic signing layer for high-frequency trading**  
> ECDSA / Ed25519 forward-engineering · 7-exchange API authentication · Rig (ARC) AI agent  
> Polar Bear Systems · Technology Lead: Murtaza Ali Imtiaz

---

## What this project is

`polar-bear-hft-crypto` is a production-quality Rust library that forward-engineers **ECDSA (secp256k1)** and **Ed25519 (Curve25519)** from their mathematical specifications and applies them to produce authenticated REST API requests for seven cryptocurrency exchanges. An optional AI agent layer powered by **Rig (ARC) / claude-sonnet-4-6** adds structured trade-analysis capabilities.

Every algorithm is implemented with full mathematical commentary derived from the original specifications (FIPS 186-5, RFC 8032, RFC 2104), making the codebase a complete, self-explanatory reference for cryptographic signing in HFT systems.

---

## Wiki pages

| Page | Contents |
|------|----------|
| **[Getting Started](Getting-Started)** | Prerequisites, setup, build, first run |
| **[Architecture](Architecture)** | Layer diagram, module map, design decisions |
| **[Cryptographic Primitives](Cryptographic-Primitives)** | ECDSA, Ed25519, HMAC - math + implementation |
| **[Exchange Authentication](Exchange-Authentication)** | All 7 exchanges - signing schemes, headers, examples |
| **[AI Agent](AI-Agent)** | Rig (ARC) HftAgent, feature flag, structured output |
| **[API Reference](API-Reference)** | Public types, traits, and functions |
| **[Testing](Testing)** | Full test inventory, running live tests |
| **[Configuration](Configuration)** | Environment variables, `.env` file, dry-run mode |
| **[CI and Tooling](CI-and-Tooling)** | GitHub Actions, rustfmt, clippy, MSRV |
| **[Contributing](Contributing)** | Dev workflow, code style, adding a new exchange |
| **[Security](Security)** | Key management, secret hygiene, side-channel notes |
| **[Changelog](Changelog)** | Version history |
| **[Bug Fixes](Bug-Fixes)** | Root-cause analysis of resolved issues |

---

## Quick start

```bash
git clone https://github.com/murtazaai/polar-bear-hft-crypto
cd polar-bear-hft-crypto
cargo run                         # ECDSA + Ed25519 + 7-exchange dry-run demo
cargo test                        # 52 deterministic tests - no API key needed
```

---

## Repository layout at a glance

```
src/
  crypto/       ← ECDSA, Ed25519, HMAC primitives
  exchange/     ← 7 exchange auth adapters (ExchangeAuth trait)
  agent/        ← Rig AI agent (--features ai-agent)
tests/          ← integration tests + live provider tests
examples/       ← runnable demos
docs/           ← architecture and DSA math docs
```

---

## Related repositories

| Repo | Description |
|------|-------------|
| [polar-bear-rig-hft](https://github.com/murtazaai/polar-bear-rig-hft) | Full HFT platform: PEV loop, Smart Order Routing, AVM, Solana |
| [polar-bear-rig-onchain](https://github.com/murtazaai/polar-bear-rig-onchain) | rig-onchain-kit, SignerContext, Jupiter swap |
| [polar-bear-arc-forge-defi](https://github.com/murtazaai/polar-bear-arc-forge-defi) | ARC Forge, sniper-bot prevention |

---

© 2026 [Murtaza Ali Imtiaz](https://github.com/murtazaai) · Polar Bear Systems
