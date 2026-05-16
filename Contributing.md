# Contributing

> This repository is published under a restricted proprietary licence for portfolio and reference purposes.  
> See [LICENSE-PBS](https://github.com/murtazaai/polar-bear-hft-crypto/blob/main/LICENSE-PBS) for permitted use.

---

## Development environment

### Prerequisites

| Tool | Minimum version | Install |
|------|----------------|---------|
| Rust stable | ≥ 1.93.1 (MSRV) | `rustup update stable` |
| `rustfmt` | bundled | `rustup component add rustfmt` |
| `clippy` | bundled | `rustup component add clippy` |

### Setup

```bash
git clone https://github.com/murtazaai/polar-bear-hft-crypto
cd polar-bear-hft-crypto
cp .env.example .env
# Optional: add ANTHROPIC_API_KEY for ai-agent tests
```

---

## Daily workflow

### Build

```bash
cargo build                          # debug
cargo build --release                # optimised
cargo build --features ai-agent      # with AI agent
```

### Test

```bash
cargo test                           # all deterministic tests
cargo test --test crypto_tests       # crypto primitives only
cargo test --test exchange_auth_tests # exchange adapters only
```

### Format

```bash
cargo fmt --all                      # format all code
cargo fmt --all -- --check           # check without modifying (CI mode)
```

### Lint

```bash
cargo clippy --all-targets -- -D warnings
cargo clippy --all-targets --features ai-agent -- -D warnings
```

### Docs

```bash
cargo doc --open
```

---

## Code style

| Rule | Detail |
|------|--------|
| Edition | Rust 2024 |
| Max line width | 100 characters (enforced by `rustfmt.toml`) |
| Imports | Crate-level granularity; `std` → external → local grouping |
| Doc comments | `//!` for module-level; `///` for items. Never `///` on macro invocation sites (triggers `unused_doc_comments`) |
| Error handling | `anyhow::Result` throughout; propagate with `?`; no `unwrap` in library code |
| Version pins | Use `^` semver ranges; never `=` exact pins in production code |

### Import style for rig-core

When working with the `ai-agent` feature, both `CompletionClient` and `ProviderClient` must be in scope for `.agent()` to resolve on `anthropic::Client` in rig-core ≥ 0.36:

```rust
use rig::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};
```

---

## Adding a new exchange adapter

1. **Add the crate** to `[dependencies]` in `Cargo.toml` if needed.
2. **Create `src/exchange/<exchange>.rs`**:
   - Add a module-level `//!` doc comment documenting the full signing scheme step-by-step
   - Implement the `ExchangeAuth` trait: `sign_order`, `sign_balance_query`, `exchange_name`
   - Add `#[cfg(test)] mod tests` covering all `sign_*` methods with dry-run credentials
3. **Declare the module** in `src/exchange/mod.rs`: `pub mod <exchange>;`
4. **Add integration tests** in `tests/exchange_auth_tests.rs`:
   - Add a dry-run fixture helper function
   - Assert all exchange-specific required headers are present
   - Assert signature format matches the exchange spec (hex length, base64 length, etc.)
5. **Update the demo** in `examples/exchange_demo.rs` to include the new exchange.
6. **Update documentation**:
   - Add a row to the exchange table in `README.md`
   - Add a section to the [Exchange Authentication](Exchange-Authentication) wiki page
   - Add an entry in `CHANGELOG.md`
   - Update `FILE_STRUCTURE.md`

### Checklist

```
[ ] src/exchange/<exchange>.rs - //! signing-scheme doc block
[ ] ExchangeAuth impl: sign_order, sign_balance_query, exchange_name
[ ] Credentials struct (HmacCredentials or custom) + from_env() fallback
[ ] Unit tests in the module file covering all sign_* methods
[ ] pub mod <exchange>; in src/exchange/mod.rs
[ ] Fixture helper + tests in tests/exchange_auth_tests.rs
[ ] examples/exchange_demo.rs updated
[ ] README.md exchange table updated
[ ] CHANGELOG.md entry added
```

---

## Adding a new cryptographic primitive

1. **Create `src/crypto/<primitive>.rs`** with:
   - A module-level `//!` doc block containing the full algorithm walkthrough (domain parameters, key gen, sign, verify) derived from the primary specification
   - A signer struct and standalone verifier struct (separate types keep private-key operations distinct from public-key operations)
   - Unit tests including any available NIST or RFC test vectors
2. **Declare the module** in `src/crypto/mod.rs`
3. **Add integration tests** in `tests/crypto_tests.rs`
4. **Update `docs/dsa_math.md`** with the mathematical reference
5. **Add to `CHANGELOG.md`**

---

## CI requirements

Every pull request must pass all CI jobs before merging:

| Job | Requirement |
|-----|-------------|
| `cargo fmt --check` | Zero formatting diffs |
| `cargo clippy -- -D warnings` | Zero lint warnings (both feature variants) |
| `cargo build --release` | Clean compile (both feature variants) |
| `cargo test --workspace` | All tests pass |
| `cargo doc` | No doc warnings |
| MSRV check (Rust 1.93.1) | `cargo check` passes on the minimum version |

Live provider tests (`#[ignore]`) are excluded from CI and must be run manually.

---

## Commit message conventions

Follow the [Conventional Commits](https://www.conventionalcommits.org/) style:

```
feat(exchange): add Deribit HMAC-SHA256 adapter
fix(agent): remove Arc wrapper on anthropic::Client
docs(wiki): add exchange authentication deep-dive
test(crypto): add NIST RFC 4231 §4.3 HMAC test vector
chore(deps): bump thiserror to ^2
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `perf`

---

## Updating the wiki

The wiki lives in a separate repository: `https://github.com/murtazaai/polar-bear-hft-crypto.wiki.git`

```bash
git clone https://github.com/murtazaai/polar-bear-hft-crypto.wiki.git
cd polar-bear-hft-crypto.wiki
# edit .md files
git add . && git commit -m "docs: update exchange authentication page"
git push
```
