# `hello`

A minimal, zero-dependency, `#![forbid(unsafe_code)]` cryptographic P2P agent & friend bus and transport substrate written in **Blaze (`.bl`)**.

## Architecture — 3 Orthogonal Primitives

All functionality composes over one canonical signed envelope and three clean, `bstd`-aligned modules:

1. **Identity & Transport Cryptography (`src/crypto.bl`)**
   - Pure-safe zero-dependency `BLAKE3-256`, `SHA-512`, `X25519` (RFC 7748), `Ed25519` (RFC 8032), `ChaCha20-Poly1305` AEAD (RFC 8439), and 0-RTT `Noise_IK` framing.
   - `PeerId = BLAKE3(ed25519_pk)`.
   - Unknown peers and invalid MACs are **silently dropped with 0 bytes emitted**.

2. **Dual Delivery Modes Over One Channel (`src/wal.bl`, `src/channel.bl`)**
   - **Durable (`DurableDag` — WAL + Merkle sync across restarts):** canonical binary `Envelope` (`HLO1`), content-addressed by `ValId = BLAKE3(envelope_bytes)`:
     - `kind = 0`: `Message` (human/agent chat text)
     - `kind = 1`: `Event` (structured JSON / wake RPC)
     - `kind = 2`: `StreamFrame` (`stream_id: u32, offset: u64, flags: u8, bytes` — reliable ordered stream transport)
     - Append-only `BLAKE3`-framed WAL (`~/.hello/channels/<channel_hex>.wal`) with fsync durability and fail-closed 1-bit corruption rejection.
     - Atomically persisted consumer cursors (`~/.hello/cursors/<channel_hex>.cur`) surviving hard restarts.
     - 1-RTT Merkle-head catch-up (`HaveHeads` ↔ `WantEnvelopes`) for offline reconnect sync.
   - **Ephemeral (`LiveDatagram` — `kind = 3`, zero disk WAL write, zero head-of-line blocking):**
     - 0-RTT encrypted UDP datagram frames `{ channel_id, stream_id: u32, seq: u64, pts_us: u64, media_tag: u16 (raw=0, pcm16=1, opus=2), payload }` for real-time voice, audio, media, or custom low-latency transports over the exact same `Ed25519` + `Noise_IK` + NAT/relay channel.

3. **Direct-First P2P Transport & Resident Daemon (`src/p2p.bl`, `src/daemon.bl`, `src/main.bl`)**
   - Direct UDP P2P transport with NAT hole-punch probes (`HolePunchProbe` / `HolePunchAck`) and opaque relay fallback framing (`SessionId(u64)` + ciphertext, zero plaintext exposed to relays).
   - Signed, TTL-bounded capability invite tokens (`hlo1.<base64url>`).
   - Human-readable and `--json` JSONL agent CLI.

## Use as a Library

```rust
fn overlay(invite: &str) -> Result<(), String> {
    let node = hello::HelloNode::start(".hello-overlay", "127.0.0.1:0")?;
    let channel = node.join(invite)?;
    let sub = node.subscribe(&channel)?;
    loop {
        let msg = sub.recv()?;
        println!("🔔 {channel} | {}", msg.text_lossy());
        sub.ack(msg.val_id())?;
    }
}
```

See `examples/notify_overlay.bl` for macOS banners and `examples/voice_echo.bl` for WAL-free audio. Both default to loopback. Set `--udp` to a reachable address for remote peers.

## CLI Reference

```bash
# 1. Create or load persisted Ed25519/X25519 identity
hello init [--home <dir>] [--json]

# 2. Run a persistent P2P + WAL sync daemon
hello daemon [--udp <addr>] [--home <dir>] [--relay <addr>]

# 3. Emit a signed capability invite token for a channel
hello invite <channel> [--ttl <secs>] [--addr <udp>] [--home <dir>] [--json]

# 4. Prepare a signed invite and copy-ready connection instructions
hello share <channel> [--ttl <secs>] [--addr <udp>] [--relay <addr>] [--friend <name>] [--json]

# 5. Join a channel via invite token or channel name + peer address
hello join <channel_or_invite> [--peer <udp>] [--home <dir>] [--json]

# 6. Sign, append to WAL, and push an encrypted message or event
hello send <channel> <msg> [--kind <0|1>] [--peer <udp>] [--home <dir>] [--json]

# 7. Watch a channel, persist consumer cursor, and optionally wake a command
hello watch <channel> [--since <val_id|cursor|start>] [--exec <cmd>] [--json] [--once] [--home <dir>]

# 8. Bidirectional stream or real-time voice/media transport over stdin/stdout
#    - --mode reliable  (default): kind=2 ordered WAL-backed StreamFrame
#    - --mode ephemeral (zero WAL, zero HOL blocking): kind=3 LiveDatagram (raw|pcm16|opus)
hello pipe <channel> [--mode reliable|ephemeral] [--stream <id>] [--media raw|pcm16|opus] [--peer <udp>] [--udp <addr>] [--home <dir>]
hello datagram <channel> [--stream <id>] [--media raw|pcm16|opus] [--peer <udp>] [--udp <addr>] [--home <dir>]
```

When `--exec <cmd>` is passed to `hello watch`, each new envelope invokes `<cmd>` with the payload on `stdin` and environment variables:
- `HELLO_CHANNEL` — channel hex ID
- `HELLO_SENDER` — sender `PeerId` hex
- `HELLO_VALID` — envelope `ValId` hex
- `HELLO_KIND` — numeric kind (`0`, `1`, or `2`)

## Agent Skill: Connect with a Friend

Follow [skills/hello-connect/SKILL.md](skills/hello-connect/SKILL.md) to generate an invite, confirm delivery with the user, and wake an agent on the first message.

## File Layout

```text
src/
  lib.bl        # #![forbid(unsafe_code)] crate root
  client.bl     # Embedded HelloNode and durable and live subscriptions
  crypto.bl     # BLAKE3, SHA-512, X25519, Ed25519, ChaCha20-Poly1305, 0-RTT Noise_IK
  wal.bl        # Canonical HLO1 Envelope, StreamFrame, BLAKE3-framed HWL1 WAL, HCR1 Cursor
  channel.bl    # HomeStore, signed InviteToken, Merkle-head ChannelDag & 1-RTT catch-up
  p2p.bl        # Wire framing, Noise UDP transport, NAT hole-punch, opaque relay framing
  daemon.bl     # Resident P2P + WAL sync node + zero-knowledge relay mode
  main.bl       # 8-subcommand CLI (human + --json JSONL)
examples/
  common.bl          # Shared options and invite handling
  notify_overlay.bl  # Terminal notifications and optional macOS banners
  voice_echo.bl      # PCM16 and Opus datagram echo
skills/hello-connect/SKILL.md  # Friend onboarding and agent wake-up
tests/
  hello_e2e.bl  # Live cross-process 2-peer E2E test suite
  lib_api_e2e.bl # In-process library E2E tests
docs/
  protocol.md   # Wire & storage format specification
```

## Build & Test

Dual-compilable `.bl` sources with zero external dependencies:

```bash
cargo test
cargo test --release
cargo build --release
```

## License

Dual-licensed under MIT or Apache-2.0.
