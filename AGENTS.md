# AGENTS.md — `hello`

`hello` is a minimal, zero-dependency, `#![forbid(unsafe_code)]` cryptographic P2P agent & friend bus and transport substrate written in Blaze (`.bl`), dual-compilable by both `blaze` and standard `rustc`/`cargo`.

## Non-Negotiables

1. **Zero external dependencies:** `[dependencies]` in `Cargo.toml` must remain empty. Every cryptographic primitive (`BLAKE3`, `SHA-512`, `X25519`, `Ed25519`, `ChaCha20-Poly1305`, `Noise_IK`), WAL, Merkle DAG, and UDP transport lives cleanly in `src/*.bl`.
2. **Zero `unsafe`:** Keep `#![forbid(unsafe_code)]` in `src/lib.bl` and `src/main.bl`.
3. **Fail-closed security:**
   - Unknown peers, untrusted senders, or invalid AEAD MACs must be dropped silently with **0 bytes emitted**.
   - Any 1-bit WAL corruption or forged/expired signature must return an explicit error and never be silently ignored.
4. **Dual-compilable `.bl` sources:** All implementation files use the `.bl` extension (`src/lib.bl`, `src/main.bl`, `src/crypto.bl`, `src/wal.bl`, `src/channel.bl`, `src/p2p.bl`, `src/daemon.bl`, `tests/hello_e2e.bl`) with `#[path = "..."]` module links so there is zero file duplication between `blaze` and `cargo`.
5. **Fast-mode Codex policy:** When delegating code edits to Codex, ALWAYS run fast mode:
   ```bash
   bunx @openai/codex@latest exec --yolo -m gpt-6.3-astra -c model_reasoning_effort=low -c service_tier=fast "<prompt>"
   ```
   Never run Codex without `-c service_tier=fast`. Keep Codex code-only; run builds, tests, and git/GitHub commands directly.

## Verification

```bash
cargo test
cargo test --release
```
