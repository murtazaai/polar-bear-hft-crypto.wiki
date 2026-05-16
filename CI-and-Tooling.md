# CI and Tooling

---

## GitHub Actions

The CI pipeline runs on every push to `main` / `develop` and on every pull request targeting `main`.

**File**: `.github/workflows/ci.yml`

### Jobs

#### `ci` - primary pipeline

Runs on `ubuntu-latest` with the stable Rust toolchain.

| Step | Command | Fails on |
|------|---------|----------|
| fmt check | `cargo fmt --all -- --check` | Any formatting difference |
| clippy (default) | `cargo clippy --all-targets -- -D warnings` | Any lint warning |
| clippy (ai-agent) | `cargo clippy --all-targets --features ai-agent -- -D warnings` | Any lint warning |
| build release (default) | `cargo build --release` | Compile error |
| build release (ai-agent) | `cargo build --release --features ai-agent` | Compile error |
| test | `cargo test --workspace` | Any test failure |
| docs | `RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc --no-deps` | Doc warning or error |

#### `msrv` - minimum supported Rust version check

Runs on `ubuntu-latest` with **Rust 1.93.1** (the declared MSRV).

| Step | Command |
|------|---------|
| cargo check | `cargo check --all-targets` |

This job ensures no APIs newer than 1.93.1 are accidentally used.

### Cache

The CI caches `~/.cargo/registry`, `~/.cargo/git`, and `target/` using a key that includes both `Cargo.toml` and `Cargo.lock` hashes:

```yaml
key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.toml', '**/Cargo.lock') }}
restore-keys: |
  ${{ runner.os }}-cargo-
```

---

## rustfmt

**File**: `rustfmt.toml`

All code is formatted with `cargo fmt --all`. Key settings:

| Setting | Value | Effect |
|---------|-------|--------|
| `edition` | `"2024"` | Rust 2024 edition formatting rules |
| `max_width` | `100` | Maximum line width |
| `imports_granularity` | `"Crate"` | Merge imports from same crate |
| `group_imports` | `"StdExternalCrate"` | `std` → external crates → local |
| `trailing_comma` | `"Vertical"` | Trailing comma on multi-line |
| `wrap_comments` | `true` | Re-flow comments at 100 cols |

Run locally:
```bash
cargo fmt --all            # auto-format
cargo fmt --all -- --check # check only (CI mode)
```

---

## Clippy

**File**: `.clippy.toml`

The project enforces zero warnings with `-D warnings`. Configuration:

| Setting | Value |
|---------|-------|
| `msrv` | `"1.93.1"` |
| `cognitive-complexity-threshold` | `30` |
| `too-many-arguments-threshold` | `10` |
| `avoid-breaking-exported-api` | `true` |

`Cargo.toml` lint table:

```toml
[lints.clippy]
all      = "warn"
pedantic = "warn"
module_name_repetitions = "allow"   # false positive for this project structure
must_use_candidate      = "allow"   # too noisy for utility functions
missing_errors_doc      = "allow"   # documented at higher level
```

Run locally:
```bash
cargo clippy --all-targets -- -D warnings
cargo clippy --all-targets --features ai-agent -- -D warnings
```

---

## Documentation

The project generates full rustdoc for all public items:

```bash
cargo doc --open                                    # local browse
RUSTDOCFLAGS="--cfg docsrs -D warnings" cargo doc  # CI equivalent
```

The `[package.metadata.docs.rs]` section enables `--cfg docsrs` on docs.rs, which makes conditional items (like the `ai-agent` feature) visible in the published documentation:

```toml
[package.metadata.docs.rs]
all-features = true
rustdoc-args = ["--cfg", "docsrs"]
```

---

## Zed IDE

**Files**: `.zed/tasks.json`, `.zed/debug.json`

Pre-configured tasks available in the Zed task runner:

| Label | Command |
|-------|---------|
| `cargo build (dev)` | `cargo build` |
| `cargo build (release)` | `cargo build --release` with `target-cpu=native` |
| `cargo build (ai-agent feature)` | `cargo build --features ai-agent` |
| `cargo test` | `cargo test --workspace -- --test-threads=8` |
| `cargo clippy (strict)` | `cargo clippy --all-targets -- -D warnings` |
| `cargo check (fast)` | `cargo check --all-targets` |
| `cargo fmt` | `cargo fmt --all` |
| `run demo-all` | `cargo run` |
| `run example: crypto_demo` | `cargo run --example crypto_demo` |
| `run example: exchange_demo` | `cargo run --example exchange_demo` |

The debug configuration launches `target/debug/polar-bear-hft-crypto` with CodeLLDB.

---

## MSRV policy

The minimum supported Rust version is **1.93.1**, pinned in both `Cargo.toml` (`rust-version = "1.93.1"`) and `.clippy.toml` (`msrv = "1.93.1"`).

To update the MSRV:
1. Change `rust-version` in `Cargo.toml`
2. Change `msrv` in `.clippy.toml`
3. Update the `msrv` CI job to use the new version
4. Document in `CHANGELOG.md`
