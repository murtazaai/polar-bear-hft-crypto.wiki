# API Reference

Complete reference for all public types, traits, and functions in `polar-bear-hft-crypto`.

---

## `crypto::ecdsa`

### `EcdsaSigner`

Secp256k1 signing key (private key + public key).

| Method | Signature | Description |
|--------|-----------|-------------|
| `generate` | `() → Self` | Generate fresh random key via CSPRNG |
| `from_bytes` | `(&[u8]) → Result<Self>` | Import 32-byte big-endian private scalar |
| `from_hex` | `(&str) → Result<Self>` | Import hex-encoded private scalar (64 chars) |
| `private_key_bytes` | `() → [u8; 32]` | Export private scalar - keep secret |
| `private_key_hex` | `() → String` | Export as 64-char hex - keep secret |
| `verifying_key_bytes_compressed` | `() → Vec<u8>` | 33-byte SEC 1 compressed public key |
| `verifying_key_bytes_uncompressed` | `() → Vec<u8>` | 65-byte SEC 1 uncompressed public key |
| `verifying_key_hex` | `() → String` | 66-char compressed hex public key |
| `sign` | `(&[u8]) → EcdsaSignatureResult` | Sign raw bytes |
| `sign_str` | `(&str) → EcdsaSignatureResult` | Sign UTF-8 string |
| `verify` | `(&[u8], &str) → Result<bool>` | Verify using own public key |

### `EcdsaVerifier`

Public-key-only verifier (no private key).

| Method | Signature | Description |
|--------|-----------|-------------|
| `from_hex` | `(&str) → Result<Self>` | Import compressed or uncompressed hex public key |
| `verify` | `(&[u8], &str) → Result<bool>` | Verify (message, hex-signature) pair |

### `EcdsaSignatureResult`

```rust
pub struct EcdsaSignatureResult {
    pub signature_bytes: Vec<u8>,   // 64 bytes: r || s big-endian
    pub signature_hex:   String,    // 128-char lowercase hex
    pub message_len:     usize,
}
```

---

## `crypto::ed25519`

### `Ed25519Signer`

Ed25519 signing key backed by a 32-byte seed.

| Method | Signature | Description |
|--------|-----------|-------------|
| `generate` | `() → Self` | Generate fresh random key |
| `from_bytes` | `(&[u8; 32]) → Self` | Import raw seed |
| `from_hex` | `(&str) → Result<Self>` | Import hex-encoded seed (64 chars) |
| `private_key_bytes` | `() → [u8; 32]` | Export seed - keep secret |
| `private_key_hex` | `() → String` | Export as 64-char hex |
| `verifying_key_bytes` | `() → [u8; 32]` | 32-byte compressed public key |
| `verifying_key_hex` | `() → String` | 64-char hex public key |
| `sign` | `(&[u8]) → Ed25519SignatureResult` | Deterministic sign |
| `sign_str` | `(&str) → Ed25519SignatureResult` | Sign UTF-8 string |
| `verify` | `(&[u8], &str) → Result<bool>` | Verify against own public key |

### `Ed25519Verifier`

| Method | Signature | Description |
|--------|-----------|-------------|
| `from_hex` | `(&str) → Result<Self>` | Import 32-byte hex public key |
| `verify` | `(&[u8], &str) → Result<bool>` | Verify (message, hex-signature) pair |

### `Ed25519SignatureResult`

```rust
#[derive(Debug, Clone, serde::Serialize)]
pub struct Ed25519SignatureResult {
    pub signature_bytes: Vec<u8>,   // 64 bytes: R || S
    pub signature_hex:   String,    // 128-char lowercase hex
    pub message_len:     usize,
}
```

---

## `crypto::hmac`

All functions return `anyhow::Result`.

| Function | Output | Description |
|----------|--------|-------------|
| `hmac_sha256(key, msg)` | `[u8; 32]` | Raw 32-byte HMAC-SHA256 digest |
| `hmac_sha256_hex(key, msg)` | `String` | 64-char lowercase hex |
| `hmac_sha256_base64(key, msg)` | `String` | 44-char standard base64 |
| `hmac_sha512(key, msg)` | `[u8; 64]` | Raw 64-byte HMAC-SHA512 digest |
| `hmac_sha512_hex(key, msg)` | `String` | 128-char lowercase hex |

---

## `exchange::auth`

### `ExchangeAuth` trait

```rust
pub trait ExchangeAuth {
    fn sign_order(&self, symbol: &str, side: &str,
                  quantity: f64, price: Option<f64>) -> Result<SignedRequest>;
    fn sign_balance_query(&self) -> Result<SignedRequest>;
    fn exchange_name(&self) -> &'static str;
}
```

### `SignedRequest`

```rust
pub struct SignedRequest {
    pub method:      String,
    pub url:         String,
    pub headers:     HashMap<String, String>,
    pub body:        Option<String>,
    pub exchange:    String,
    pub description: String,
}

impl SignedRequest {
    pub fn display(&self);   // prints safe formatted summary (no secrets)
}
```

### `HmacCredentials`

```rust
pub struct HmacCredentials {
    pub api_key:    String,
    pub api_secret: String,
}

impl HmacCredentials {
    pub fn new(api_key, api_secret) -> Self;
    pub fn from_env(key_var, secret_var) -> Result<Self>;
}
```

### Timestamp utilities

```rust
pub fn timestamp_ms()      -> u64;     // milliseconds
pub fn timestamp_s()       -> u64;     // seconds
pub fn timestamp_iso8601() -> String;  // "2024-01-15T12:00:00.000Z"
```

---

## `exchange::` - per-exchange auth structs

| Type | Constructor | Notes |
|------|-------------|-------|
| `BinanceAuth` | `new(HmacCredentials)` / `from_env()` | |
| `KrakenAuth` | `new(HmacCredentials)` / `from_env()` | API secret must be base64 |
| `OkxAuth` | `new(OkxCredentials)` / - | |
| `OkxCredentials` | `new(key, secret, passphrase)` / `from_env()` | |
| `BybitAuth` | `new(HmacCredentials)` / `from_env()` | |
| `CoinbaseAuth` | `new(HmacCredentials)` / `from_env()` | |
| `KuCoinAuth` | `new(KuCoinCredentials)` / - | |
| `KuCoinCredentials` | `new(key, secret, passphrase)` / `from_env()` | |
| `HyperliquidAuth` | `new(Ed25519Signer)` / `from_env()` | |

`HyperliquidAuth` additional methods:

```rust
pub fn public_key_hex(&self) -> String;
pub fn sign_action(&self, action: HyperliquidAction) -> Result<SignedHyperliquidAction>;
pub fn order_action(symbol, side, qty, price) -> HyperliquidAction;
pub fn sign_order_request(symbol, side, qty, price) -> Result<SignedRequest>;
```

---

## `agent::hft_agent` *(feature = ai-agent)*

### `HftAgent`

```rust
pub struct HftAgent { /* private */ }

impl HftAgent {
    pub fn new() -> Result<Self>;   // reads ANTHROPIC_API_KEY
    pub async fn analyse_trade(
        &self,
        symbol:   &str,
        side:     &str,
        quantity: f64,
        price:    Option<f64>,
        exchange: &str,
    ) -> Result<String>;            // JSON: { action, reason, risk_level, exchange }
}

impl Default for HftAgent {
    fn default() -> Self;           // panics if ANTHROPIC_API_KEY absent
}
```

---

## Error handling

All fallible functions return `anyhow::Result<T>`. Error messages include contextual detail - e.g.:

```
invalid ECDSA private key bytes: invalid scalar
hex decode error: odd number of digits
Ed25519 seed must be exactly 32 bytes, got 16
HMAC-SHA256 key error: invalid length 0
```

The library uses `thiserror` for structured error types internally and propagates errors via `?` throughout.
