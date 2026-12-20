# `hello` Wire & Storage Protocol Specification (`HLO1`)

## 1. Cryptographic Primitives

All primitives are implemented in pure safe Blaze (`.bl`) with `#![forbid(unsafe_code)]` and zero external dependencies:

- **Hash / KDF:** `BLAKE3-256` (standard, keyed, and derive-key modes)
- **Signatures:** `Ed25519` (RFC 8032, strict canonical `S < L` verification) over `SHA-512` (FIPS 180-4)
- **Key Agreement:** `X25519` (RFC 7748)
- **AEAD:** `ChaCha20-Poly1305` (RFC 8439)
- **Identity:**
  - `seed`: 32 random bytes persisted in `<home>/identity.key`
  - `ed25519_pk = Ed25519::public_key(seed)`
  - `x25519_sk = clamp(BLAKE3_derive("hello-x25519-static-v1", seed))`
  - `x25519_pk = X25519::base(x25519_sk)`
  - `PeerId = BLAKE3(ed25519_pk)`

## 2. Canonical Signed Envelope (`HLO1`)

All integers are little-endian:

| Field | Size | Description |
|---|---|---|
| `magic` | 4 B | ASCII `"HLO1"` |
| `channel_id` | 32 B | `BLAKE3_derive("hello-channel-v1", name)` or raw 32-byte ID |
| `seq` | 8 B | Monotonic channel sequence hint (`u64`) |
| `parent_count` | 1 B | Number of DAG parents (`0`, `1`, or `2`) |
| `parents` | 64 B | Two 32-byte `ValId` slots (unused slots MUST be all `0x00`) |
| `sender` | 32 B | `PeerId` (`BLAKE3(sender_ed25519_pk)`) |
| `kind` | 2 B | `0 = Message`, `1 = Event`, `2 = StreamFrame` |
| `payload_len` | 4 B | Byte length of `payload` (`u32`) |
| `payload` | `payload_len` B | Application or `StreamFrame` payload |
| `sig` | 64 B | `Ed25519::sign(sender_sk, envelope[..len-64])` |

- **Content Address:** `ValId = BLAKE3(full_envelope_bytes)` (including `sig`).
- **StreamFrame Payload (`kind = 2`, durable reliable ordered):**
  `stream_id (u32 LE) | offset (u64 LE) | flags (u8; bit 0 = FIN) | bytes (...)`

## 2b. Ephemeral Live Datagram (`LiveDatagram`, `kind = 3`)

For real-time voice, audio, media, and low-latency transports, `LiveDatagram` bypasses the disk WAL completely (**zero WAL writes, zero head-of-line blocking**) while reusing the exact same authenticated `Ed25519` + 0-RTT `Noise_IK` / `NoiseTransport` + NAT/relay channel:

| Field | Size | Description |
|---|---|---|
| `channel_id` | 32 B | Channel identifier |
| `stream_id` | 4 B | Logical media/transport stream ID (`u32 LE`) |
| `seq` | 8 B | Monotonic datagram sequence number (`u64 LE`) |
| `pts_us` | 8 B | Presentation timestamp in microseconds (`u64 LE`) |
| `media_tag` | 2 B | `0 = raw`, `1 = pcm16`, `2 = opus` (or custom `u16 LE`) |
| `payload_len` | 4 B | Payload byte length (`u32 LE`) |
| `payload` | `payload_len` B | Raw media / audio / custom datagram bytes |

## 3. Append-Only WAL (`HWL1`) & Cursor (`HCR1`)

### WAL Frame (`<home>/channels/<channel_hex>.wal`)

```text
[magic: "HWL1" (4 B)] [len: u32 LE (4 B)] [envelope_bytes (len B)] [blake3 (32 B)]
```

`blake3 = BLAKE3(magic || len_le || envelope_bytes)`.
On open or reload, every frame from offset 0 is verified for magic, length bounds, `BLAKE3` integrity, and canonical `HLO1` envelope decoding. Any 1-bit flip or trailing truncation fails closed.

### Persisted Consumer Cursor (`<home>/cursors/<channel_hex>.cur`)

```text
[magic: "HCR1" (4 B)] [next_index: u64 LE (8 B)] [last_val_id (32 B)] [has_last: u8 (1 B)] [blake3 (32 B)]
```

Written via temp file + `sync_data()` + atomic rename.

## 4. Capability Invite Token (`hlo1.<base64url>`)

Signed by the inviter's `Ed25519` key over:

```text
magic("HLI1") | channel_id(32) | channel_name_len(u16) | channel_name |
inviter_ed25519_pk(32) | inviter_x25519_pk(32) | udp_addr_len(u16) | udp_addr |
issued_at(u64 LE) | expires_at(u64 LE) | sig(64)
```

Receivers reject tokens with invalid signatures or `now > expires_at`.

## 5. P2P Transport, 0-RTT `Noise_IK`, & Opaque Relay Framing

### Outer UDP Frame Types

- `0x01` — **`NoiseIk0Rtt`**: `[0x01] [ephemeral_x25519_pk (32)] [enc_initiator_keys (64+16)] [enc_payload (N+16)]`
  - Uses `Noise_IK_25519_ChaChaPoly_BLAKE3`.
  - Decryption binds both `es = X25519(e, rs)` and `ss = X25519(s, rs)`.
  - Unknown peers (without a valid invite capability signed by the responder) or invalid AEAD tags are **silently dropped with 0 bytes emitted**.
- `0x02` — **`NoiseTransport`**: `[0x02] [session_id (8)] [nonce (8)] [aead_ciphertext (N+16)]`
- `0x03` — **`RelayForward`**: `[0x03] [session_id (8)] [opaque_ciphertext (...)]`
  - Relays route strictly by rotating `SessionId(u64)` and never observe plaintext or peer identities.

### Inner Encrypted Protocol Messages

- `0x10` — `EnvelopePush(Envelope)`
- `0x11` — `HaveHeads { channel_id, heads: Vec<ValId> }`
- `0x12` — `WantEnvelopes { channel_id, missing_ids: Vec<ValId>, have_heads: Vec<ValId> }`
- `0x13` — `JoinAnnounce { invite_token_bytes, joiner_ed25519_pk, joiner_x25519_pk, udp_addr, joiner_sig }`
- `0x14` — `HolePunchProbe { nonce: u64 }`
- `0x15` — `HolePunchAck { nonce: u64, observed_addr: String }`
- `0x16` — `LiveDatagram(LiveDatagram)` (ephemeral `kind = 3`, zero WAL write, zero HOL blocking)

### 1-RTT Merkle-Head Catch-Up

On reconnect, a peer sends `HaveHeads { channel_id, heads }`. The responder computes the ancestor closure of `heads` in its local channel DAG and immediately streams all envelopes outside that closure in topological order, while requesting any unknown remote heads via `WantEnvelopes`.
