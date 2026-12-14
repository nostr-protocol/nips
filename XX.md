NIP-XX
======

Scruple Tips
------------

`draft` `optional`

This NIP defines a replaceable `kind:10022` **Scruple Tip Configuration** event and a `kind:9322` **Scruple Tip** event for sending, validating, and displaying [SIP-0002](https://github.com/scruple-money/sips/blob/master/sip-0002.md) post-quantum Scruple (`XSL`) eCash tips on Nostr.

A Scruple Tip embeds a P2PK-locked `scashA...` eCash token directly inside a Nostr event so that the locked payment itself serves as the tip receipt. Because spending the note requires a valid SQIsign Round-3 Level 1 signature from the recipient's advertised public key, tips can be sent asynchronously while the recipient is offline—with no zap server, LNURL endpoint, or interactive invoice flow.

Amounts are denominated in **`grains`** (`1 XSL = 100,000,000 grains`).

## Protocol flow

```text
  Sender Client            Scruple Federation           Nostr Relays          Observer Clients        Recipient Client
  ─────────────            ──────────────────           ────────────          ────────────────        ────────────────
        │                          │                          │                      │                       │
        │                                       (0) Publish kind:10022 (pubkey, mint, relay)                 │
        │                          │                          │◀─────────────────────┼───────────────────────┤
        │                                       (0) Publish kind:10002 (NIP-65 fallback relays)              │
        │                          │                          │◀─────────────────────┼───────────────────────┤
        │                          │                          │                      │                       │
        │  (1) Fetch recipient kind:10022 (& kind:10002)      │                      │                       │
        │──────────────────────────┼─────────────────────────▶│                      │                       │
        │◀─────────────────────────┼──────────────────────────│                      │                       │
        │                          │                          │                      │                       │
        │  (2) GET /v1/info (verify fed_id & 3M > 2N)         │                      │                       │
        │─────────────────────────▶│                          │                      │                       │
        │◀─────────────────────────│                          │                      │                       │
        │                          │                          │                      │                       │
        │  (3) POST /v1/swap (STARK proof -> P2pkLock output) │                      │                       │
        │─────────────────────────▶│                          │                      │                       │
        │◀─────────────────────────│  leaf_index + ML-DSA sigs│                      │                       │
        │                          │                          │                      │                       │
        │  (4) Encode scashA... & publish kind:9322 (+ salt)  │                      │                       │
        │──────────────────────────┼─────────────────────────▶│                      │                       │
        │                          │                          │                      │                       │
        │                          │                          │  (5) REQ kind:9322 (#e / #p)                 │
        │                          │                          │◀─────────────────────│                       │
        │                          │                          │─────────────────────▶│                       │
        │                          │                          │                      │ (6) Decode scashA..., │
        │                          │                          │                      │     check salt & cm   │
        │                          │  (6b, optional) GET /v1/merkle/subtree/...      │                       │
        │                          │◀─────────────────────────┼──────────────────────│                       │
        │                          │──────────────────────────┼─────────────────────▶│                       │
        │                          │                          │                      │                       │
        │                          │                          │  (7) REQ kind:9322 (#p & #u)                 │
        │                          │                          │◀─────────────────────┼───────────────────────│
        │                          │                          │──────────────────────┼──────────────────────▶│
        │                          │                          │                      │                       │
        │                          │  (8) GET /v1/merkle/subtree + POST /v1/swap     │                       │
        │                          │      (STARK proof + SQIsign receiver signature) │                       │
        │                          │◀─────────────────────────┼──────────────────────┼───────────────────────│
        │                          │──────────────────────────┼──────────────────────┼──────────────────────▶│
        │                          │      new HD note (mandatory swap-on-receipt)    │                       │
```

1. **Recipient setup:** A user who wants to receive Scruple Tips derives a dedicated 83-byte SQIsign Round-3 Level 1 keypair and publishes a replaceable `kind:10022` event listing their active `pubkey`, accepted `mint` federations, optional `pubkey_prev` historical keys, and optional `relay` endpoints (see [Appendix A](#appendix-a-recipient-discovery-kind10022)).
2. **Discovery and UI:** When rendering a user's profile or post, a client fetches the author's `kind:10022` event. If a valid active `pubkey` and at least one `mint` tag are present, the client MAY display a tip button.
3. **Federation validation:** When the sender chooses a tip amount (in `grains`) and optional comment, the sender's client selects a federation listed in the recipient's `kind:10022` `mint` tags, verifies the federation's `GET /v1/info` metadata (`3M > 2N` BFT quorum safety and `federation_id` per SIP-0002), and verifies that the tip amount strictly exceeds the federation's `swap_fee_grains`.
4. **Creating the P2PK-locked note:** The sender's client constructs a SIP-0002 `P2pkLock` targeting the recipient's active `pubkey` (with `locktime = 0` for irrevocable tips, or a future Unix timestamp + `refund_pk` for expiring tips), derives each note's `secret` using the SIP-0002 `scruple-ecash-context-v1` attribution construction with a fresh 32-byte random `salt` (see [Appendix D](#appendix-d-locking-and-claiming-notes-at-the-federation)), computes the output commitment `cm`, and submits a STARK-proven `POST /v1/swap` to the federation. After verifying at least `M` distinct ML-DSA-65 guardian signatures on the `SwapResponse`, the sender encodes the resulting note (`out_tree_id`, `leaf_index`, `amount`, `secret`, `lock_desc`) into a portable `scashA...` (`TokenV1`) string (see [Appendix C](#appendix-c-tokenv1-scasha-and-p2pklock-binary-wire-format)).
5. **Publishing the Scruple Tip:** The sender's client builds and signs a `kind:9322` event carrying the `scashA...` token, `salt`, `p` tag, `u` tag (`federation_id`), and optional `e`/`a`/`k`/`amount` tags (see [Appendix B](#appendix-b-scruple-tip-event-kind9322)), and publishes it to the recipient's `kind:10022` relays (falling back to [NIP-65](65.md) `kind:10002` read relays if no `relay` tags are listed) as well as any relays relevant to the tipped event. To tip anonymously, the sender MAY sign `kind:9322` with a fresh ephemeral Nostr keypair.
6. **Observer display (fast offline default):** Observer clients query `kind:9322` events for a post or profile (`#e`, `#a`, or `#p`). For each event, the client decodes the `scash` tag locally with zero mint network calls, verifies `token.fed_id` matches the `u` tag and an accepted `mint` in the recipient's `kind:10022`, checks that every note's `P2pkLock.receiver_pk` matches the recipient's active `pubkey` or a listed `pubkey_prev`, verifies context-bound `salt` attribution if present, computes each note's commitment `cm`, deduplicates notes across events by `cm`, and displays the summed amount in `grains` (see [Appendix E](#appendix-e-validating-and-displaying-scruple-tips)).
7. **Optional cryptographic verification:** Observer clients that require strong anti-spoofing (e.g., for high-value tips or leaderboards) MAY additionally verify each note's Merkle inclusion against the federation's ML-DSA-65–attested 1,024-leaf subtree via `GET /v1/merkle/subtree/{tree_id}/{leaf_index / 1024}` (see [Appendix E, Mode 2](#mode-2-optional-cryptographic-mint-verification)).
8. **Recipient claiming (mandatory swap-on-receipt):** When the recipient comes online, their client subscribes to their configured tip relays for `kind:9322` events matching their `#p` pubkey and accepted `#u` federation IDs (see [Appendix F](#appendix-f-receiving-and-claiming-tips)). For each unclaimed tip, the recipient's wallet fetches the 1,024-leaf subtree, computes `spend_digest`, signs it with their SQIsign private key (`P2pkWitness::Receiver`), and executes a STARK-proven `POST /v1/swap` into a fresh seed-derived HD note with an encrypted recovery hint (optionally batching up to 4 notes sharing the same `(fed_id, tree_id)` into one swap).
9. **Optional refund on expiry:** If the sender created the tip with `locktime > 0` and the recipient has not claimed it before the federation's consensus `epoch_timestamp >= locktime`, the sender MAY reclaim the note via `POST /v1/swap` using `P2pkWitness::Refund` signed by `refund_pk`.

## Reference and examples

### Appendix A: Recipient Discovery (`kind:10022`)

To advertise Scruple Tip support without risking field-stripping by clients that edit `kind:0` profile JSON, a user publishes a replaceable [NIP-01](01.md) `kind:10022` event (analogous to [NIP-61](61.md) `kind:10019`):

```json
{
  "id": "4b9c8d7e6f5a4b3c2d1e0f9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c",
  "pubkey": "32e1827635450ebb3c5a7d12c1f8e7b2b514439ac10a67eef3d9fd9c5c68e245",
  "created_at": 1800000000,
  "kind": 10022,
  "content": "",
  "tags": [
    ["pubkey", "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef012345"],
    ["pubkey_prev", "fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba9876543210fedcba"],
    ["mint", "a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f90", "https://mint.example.com"],
    ["relay", "wss://relay1.example.com"],
    ["relay", "wss://relay2.example.com"]
  ],
  "sig": "..."
}
```

Tag requirements:

| Tag | Format | Required | Description |
| --- | --- | --- | --- |
| `pubkey` | `["pubkey", "<sqisign-pk-166-hex>"]` | Yes (exactly one) | Active 83-byte SQIsign Round-3 Level 1 public key encoded as exactly 166 lowercase hexadecimal characters. Senders MUST lock new tips to this key. Clients SHOULD derive a dedicated SQIsign keypair for Nostr tips separate from other wallet keys, and MUST NOT substitute the user's secp256k1 Nostr public key. |
| `pubkey_prev` | `["pubkey_prev", "<old-sqisign-pk-166-hex>"]` | Optional (0 or more) | Retired 83-byte SQIsign public keys (166 lowercase hex chars) kept so observers continue validating historical tips after a key rotation. Senders MUST NOT lock new tips to a `pubkey_prev` key. |
| `mint` | `["mint", "<fed_id>", "<gateway_url>"]` | Yes (1 or more) | Accepted SIP-0002 federation: 64-char lowercase hex `federation_id` and reachable guardian gateway URL (`https://` or Tor `.onion`). Clients SHOULD normalize trailing slashes. |
| `relay` | `["relay", "<wss://...>"]` | Optional (0 or more) | Relays where the recipient monitors incoming `kind:9322` tips. If omitted, senders and recipients fall back to the recipient's [NIP-65](65.md) `kind:10002` read relays. |

* Senders MUST NOT send tips on federations absent from `mint` tags, as the recipient's client will not subscribe to `#u` tags for unlisted federations and the funds could go unclaimed.
* When rotating their receiving key, a recipient updates `kind:10022` by placing the new key in `pubkey` and moving the previous key into a `pubkey_prev` tag. Recipients SHOULD keep the old private key in local storage until any in-flight tips locked to it have been swept.

### Appendix B: Scruple Tip Event (`kind:9322`)

A `kind:9322` event is a regular [NIP-01](01.md) event published by the sender (or an ephemeral keypair for anonymous tips).

```json
{
  "id": "e7a1f3b2c4d5e6f708192a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f",
  "pubkey": "97c70a44366a6535c145b333f973ea86dfdc2d7a99da618c40c64705ad98e322",
  "created_at": 1800000000,
  "kind": 9322,
  "content": "Great post!",
  "tags": [
    ["scash", "scashAAQE..."],
    ["salt", "0f1e2d3c4b5a69788796a5b4c3d2e1f00f1e2d3c4b5a69788796a5b4c3d2e1f0"],
    ["p", "32e1827635450ebb3c5a7d12c1f8e7b2b514439ac10a67eef3d9fd9c5c68e245"],
    ["u", "a1b2c3d4e5f60718293a4b5c6d7e8f90a1b2c3d4e5f60718293a4b5c6d7e8f90", "https://mint.example.com"],
    ["amount", "5000"],
    ["e", "9ae37aa68f48645127299e9453eb5d908a0cbb6058ff340d528ed4d37c8994fb", "wss://relay.example.com"],
    ["k", "1"]
  ],
  "sig": "f2cb581a84ed10e4dc84937bd98e27acac71ab057255f6aa8dfa561808c981fe8870f4a03c1e3666784d82a9c802d3704e174371aa13d63e2aeaf24ff5374d9d"
}
```

| Tag | Format | Required | Description |
| --- | --- | --- | --- |
| `scash` | `["scash", "<scashA...>"]` | Yes (exactly one) | Canonical SIP-0002 `TokenV1` string carrying 1..=4 P2PK-locked notes. |
| `salt` | `["salt", "<64-hex>"]` | Recommended | 32-byte random salt (64 lowercase hex chars) used with SIP-0002 `scruple-ecash-context-v1` to cryptographically bind each note's `secret` to `(pubkey, p, e, a)` so third parties cannot copy the token and steal credit (see [Appendix D](#context-bound-note-secrets-attribution)). |
| `p` | `["p", "<recipient-pubkey>"]` | Yes (exactly one) | 32-byte lowercase hex Nostr pubkey of the tip recipient. |
| `u` | `["u", "<fed_id>", "<gateway_url>"]` | Yes (exactly one) | 64-char lowercase hex `federation_id` (matching `token.fed_id`) and optional gateway URL hint. |
| `amount` | `["amount", "<grains>"]` | Optional | Base-10 integer string of total `grains`. Informational only; decoded `scash` note amounts are authoritative. |
| `e` | `["e", "<event-id>", "<relay-hint>"]` | Optional | Hex event ID of the tipped event. MUST be included when tipping a regular event rather than a profile. |
| `a` | `["a", "<kind>:<pubkey>:<d>", "<relay-hint>"]` | Optional | Event coordinate when tipping an addressable event (e.g., NIP-23 long-form article). |
| `k` | `["k", "<kind>"]` | Optional | Stringified kind of the tipped event. |

The event's `.content` MAY contain an optional human-readable message accompanying the tip.

### Appendix C: `TokenV1` (`scashA...`) and `P2pkLock` Binary Wire Format

So that any Nostr client can decode and inspect a `scash` tag offline without depending on a specific SDK, this appendix reproduces the normative SIP-0002 v1.1 `TokenV1` and `P2pkLock` wire encoding.

#### Outer String Framing

```text
checksum = BLAKE3("scruple-ecash-token-v1" || payload_bytes)[0..4]
token    = "scashA" || base64url_nopad(payload_bytes || checksum)
```

* Prefix MUST be the literal ASCII string `"scashA"`.
* Base64 encoding MUST be unpadded URL-safe Base64 (RFC 4648 Section 5).
* Decoders MUST verify the trailing 4-byte BLAKE3 checksum before parsing `payload_bytes`.

#### `TokenV1` Payload Layout

All variable-length integers (`varint`) use canonical minimal unsigned LEB128 encoding; decoders MUST reject overlong varints and any trailing bytes after the last note.

```text
version      : u8             // MUST be 0x01
suite_id     : u8             // 0x01 = PQ-STARK-BLAKE3 (MUST NOT be 0x00)
fed_id       : [u8; 32]       // 32-byte federation_id
url_len      : varint         // 0..=256
gateway_url  : [u8; url_len]  // UTF-8 gateway URL
memo_len     : varint         // 0..=256
memo         : [u8; memo_len] // UTF-8 memo
note_count   : varint         // 1..=256 (1..=4 recommended for single-swap claiming)
notes        : [CompactNote; note_count]
```

#### `CompactNote` Layout

```text
tree_id      : varint         // u32 commitment tree ID
leaf_index   : varint         // u32 leaf index (MUST be < 2^28)
amount       : varint         // u64 amount in grains (MUST satisfy 1 <= amount < 2^62)
flags        : u8             // bit 0 (0x01) = has_lock_descriptor; bits 1..7 MUST be 0
secret       : [u8; 32]       // 32-byte note secret
// Present if and only if (flags & 0x01) != 0:
lock_len     : varint         // 1..=512
lock_desc    : [u8; lock_len] // serialized LockDescriptor
```

#### `P2pkLock` Descriptor Layout (175 bytes)

For Scruple Tips, every `CompactNote` MUST set `flags = 0x01` and carry a `P2pkLock` descriptor (`lock_len == 175`):

```text
lock_tag     : u8             // MUST be 0x01 (LOCK_TAG_P2PK)
receiver_pk  : [u8; 83]       // recipient's 83-byte SQIsign Round-3 Level 1 public key
locktime     : u64_le         // 0 = irrevocable; >0 = Unix timestamp checked against BFT epoch_timestamp
refund_pk    : [u8; 83]       // sender's 83-byte SQIsign pubkey (or [0u8; 83] when locktime == 0)
```

The note's 32-byte `lock_hash` is computed as:

```text
lock_hash = BLAKE3("scruple-ecash-p2pk-v1" || receiver_pk || u64_le(locktime) || refund_pk)
```

### Appendix D: Locking and Claiming Notes at the Federation

#### Context-Bound Note Secrets (Attribution)

Because `scashA...` does not embed sender identity or target post metadata, senders SHOULD derive each tip note's 32-byte `secret` using the SIP-0002 §3.7 `scruple-ecash-context-v1` construction so that third parties cannot copy a real `scashA...` token and repost it under their own pubkey or on a different event:

```text
e_val = first "e" tag value (lowercase 64-char hex, or empty "" if absent)
a_val = first "a" tag value (UTF-8 coordinate, or empty "" if absent)

context_hash = BLAKE3(
  "scruple-nostr-tip-v1"
  || sender_pubkey (32 B)         // raw bytes of kind:9322 .pubkey (including ephemeral keys)
  || recipient_pubkey (32 B)      // raw bytes of "p" tag value
  || u32_le(e_val.len()) || utf8(e_val)
  || u32_le(a_val.len()) || utf8(a_val)
)

salt       = random_32_bytes()    // kept private during swap; published in kind:9322 ["salt", hex(salt)]
secret[i]  = BLAKE3(
  "scruple-ecash-context-v1"
  || context_hash (32 B)
  || u32_le(i)                    // 0-based note index in TokenV1.notes
  || salt (32 B)
)
```

`salt` is never sent to the federation; it is disclosed only in the `salt` tag of the published `kind:9322` event.

#### Locking a Tip (Sender)

1. The sender fetches `GET /v1/info` from the recipient's federation gateway, verifies `3M > 2N` quorum safety (or `1-of-1` in `single_node_dev`) and `federation_id`, and reads `trees.active_tree_id` and `fees.swap_fee_grains`.
2. The sender selects 1..=4 unspent notes covering `tip_amount + swap_fee_grains` (with `tip_amount > swap_fee_grains`), refreshes their 1,024-leaf Merkle subtree bucket via `GET /v1/merkle/subtree/{in_tree_id}/{leaf_index / 1024}`, and computes for each tip output `i`:
   ```text
   secret     = BLAKE3("scruple-ecash-context-v1" || context_hash || u32_le(i) || salt)
   note_id    = BLAKE3("scruple-ecash-noteid-v1" || secret)
   lock_hash  = BLAKE3("scruple-ecash-p2pk-v1" || bob_active_pubkey || u64_le(locktime) || refund_pk)
   tip_cm     = BLAKE3("scruple-ecash-cm-v1" || fed_id || u32_le(out_tree_id) || u64_le(tip_amount) || lock_hash || note_id)
   ```
3. The sender generates a SIP-0002 Winterfell FRI STARK proof (`<= 65,536` B; clients SHOULD run `suite_id = 0x01` proving asynchronously off the UI thread, as measured desktop proving takes ~1.3–4.7 s and mobile ARM64 is slower) conserving value across inputs, optional sender HD change output, `tip_cm`, and `swap_fee_grains`, and submits `POST /v1/swap`:
   ```json
   {
     "request_id": "swap_tip_0123456789abcdef",
     "in_tree_id": 0,
     "out_tree_id": 0,
     "anchor_root": "<64-hex>",
     "nullifiers": ["<64-hex>"],
     "out_commitments": ["<64-hex change cm>", "<64-hex tip_cm>"],
     "in_lock_hashes": ["0000000000000000000000000000000000000000000000000000000000000000"],
     "fee": 1,
     "bind_digest": "<64-hex>",
     "stark_proof_b64": "<base64 STARK proof>",
     "lock_witnesses": [],
     "recovery_hints": [{ "tag": "<32-hex>", "ciphertext": "<hex>" }]
   }
   ```
4. The federation returns `leaf_indices`, `new_root`, `epoch_id`, `epoch_timestamp`, and `guardian_sigs`. After verifying at least `M` distinct ML-DSA-65 guardian signatures, the sender encodes the tip note (`out_tree_id`, `leaf_indices[tip_idx]`, `tip_amount`, `secret`, `P2pkLock` bytes) as `scashA...` and publishes `kind:9322` (with the `salt` tag).

#### Claiming a Tip (Recipient Mandatory Swap-on-Receipt)

Because the `scashA...` note's `secret` was generated by the sender, the recipient MUST immediately swap it into a fresh seed-derived HD note with an encrypted recovery hint:

1. Fetch the 1,024-leaf subtree `GET /v1/merkle/subtree/{tree_id}/{leaf_index / 1024}` and verify inclusion of each incoming note's `merkle_leaf(cm)`.
2. Derive a fresh receiver HD `secret_rx`, output commitment `out_cm` (`out_amount = sum(in_amounts) - swap_fee_grains`, `lock_hash = [0u8; 32]`), and encrypted `recovery_hint`.
3. Compute `bind_digest` and the external SQIsign spend authorization digest:
   ```text
   spend_digest = BLAKE3(
     "scruple-ecash-spend-v1"
     || fed_id (32 B)
     || u32_le(in_tree_id)
     || u32_le(out_tree_id)
     || u8(k_in)  || nullifiers[0..k_in]
     || u8(k_out) || out_commitments[0..k_out]
     || u64_le(0) // melt_amount = 0 for swaps
     || u64_le(fee)
     || bind_digest (32 B)
   )
   ```
4. Sign `spend_digest` with the recipient's matching SQIsign private key (`176`-byte compressed signature) and attach a `LockAuthorization` entry in `lock_witnesses` for each locked input:
   ```json
   {
     "input_index": 0,
     "descriptor": {
       "type": "p2pk",
       "receiver_pk": "<166-hex>",
       "locktime": 0,
       "refund_pk": "<166-hex>"
     },
     "witness": {
       "type": "p2pk",
       "path": "receiver",
       "sig": "<352-hex (176-byte SQIsign sig)>"
     }
   }
   ```
5. Submit `POST /v1/swap` with `in_lock_hashes` set to each note's `lock_hash`, verify `>= M` ML-DSA-65 `guardian_sigs` on the response, and store the new HD note.

#### Reclaiming an Expired Tip (Sender Refund Path)

If a tip was locked with `locktime > 0` and remains unspent once the federation's consensus `epoch_timestamp >= locktime`, the sender MAY execute the same `POST /v1/swap` flow using `"path": "refund"` signed by `refund_pk`.

### Appendix E: Validating and Displaying Scruple Tips

Observer clients retrieve tips for an event or user using standard [NIP-01](01.md) filters:

```json
{ "kinds": [9322], "#e": ["<event-id>"] }
```

```json
{ "kinds": [9322], "#p": ["<recipient-pubkey>"] }
```

#### Mode 1: Fast Offline Validation (Default)

Clients SHOULD perform all of the following checks locally (zero HTTP requests to any mint) before displaying or tallying a `kind:9322` event:

1. Verify the `kind:9322` event's Nostr signature and required tags (`scash`, `p`, `u`).
2. Strictly decode the `scash` tag according to [Appendix C](#appendix-c-tokenv1-scasha-and-p2pklock-binary-wire-format) (prefix, Base64url, 4-byte BLAKE3 checksum, canonical varints, zero trailing bytes).
3. Verify `hex(token.fed_id)` equals the `u` tag value and matches a `mint` tag in the recipient's `kind:10022` event. Ignore tips referencing unlisted federations.
4. For every `CompactNote` at index `i` in `token.notes`:
   - Verify `flags == 0x01`, `lock_desc` decodes to a valid `P2pkLock` (`tag 0x01`), and `hex(lock.receiver_pk)` equals either the recipient's active `pubkey` or a `pubkey_prev` tag in `kind:10022`.
   - If a `salt` tag is present, decode its 32 bytes, recompute `context_hash` from `(event.pubkey, p, e, a)`, and verify `BLAKE3("scruple-ecash-context-v1" || context_hash || u32_le(i) || salt) == note.secret`. Reject events whose `salt` tag does not match. (If `salt` is omitted, clients MAY treat the tip as unattributed.)
   - Compute the note commitment `cm` locally:
     ```text
     note_id   = BLAKE3("scruple-ecash-noteid-v1" || secret)
     lock_hash = BLAKE3("scruple-ecash-p2pk-v1" || receiver_pk || u64_le(locktime) || refund_pk)
     cm        = BLAKE3("scruple-ecash-cm-v1" || fed_id || u32_le(tree_id) || u64_le(amount) || lock_hash || note_id)
     ```
5. Clients SHOULD ignore (or visually mark as pending/refundable) notes with `lock.locktime > 0`, as the sender can reclaim them after `locktime`.
6. **Deduplicate notes across events by `cm`** (NOT by `(fed_id, tree_id, leaf_index)`). Because `cm` commits to `(fed_id, tree_id, amount, lock_hash, secret)`, exact copies produce the same `cm` while fabricated notes claiming an occupied `leaf_index` cannot shadow real tips. If two events share the same `cm` and only one carries a valid `salt` context binding, prefer the attributed event.
7. Sum the decoded `note.amount` values (ignoring the informational `amount` tag if it disagrees) and display the total in `grains` (or formatted `XSL`).

#### Mode 2: Optional Cryptographic Mint Verification

Clients that require cryptographic proof that a tip was genuinely issued on the recipient's federation MAY additionally verify each note against the federation gateway:

1. Fetch `GET /v1/info` (cacheable per `fed_id`) and verify `3M > 2N` quorum safety and `compute_federation_id(...) == token.fed_id`.
2. Using each `CompactNote`'s `cm` computed in Mode 1, compute `merkle_leaf = BLAKE3("scruple-ecash-mleaf-v1" || cm)`.
3. Fetch `GET /v1/merkle/subtree/{tree_id}/{leaf_index / 1024}` (1,024-leaf bucket, cacheable across tips) and `GET /v1/merkle/root/{tree_id}` to obtain the attested `leaf_count` and `anchor_root`.
4. Verify at least `M` distinct registered guardians signed the canonical `EpochAttestation` digest with NIST FIPS-204 ML-DSA-65 (context `b"scruple-ecash-bft-v1"`):
   ```text
   attest_digest = BLAKE3(
     "scruple-ecash-epoch-v1"
     || fed_id (32 B)
     || u64_le(epoch_id)
     || u64_le(epoch_timestamp)
     || u32_le(tree_id)
     || u32_le(leaf_count)
     || anchor_root (32 B)
   )
   ```
5. Verify that `leaves[leaf_index % 1024] == merkle_leaf` and that hashing the 1,024-leaf bucket together with `upper_siblings` (18 levels using `BLAKE3("scruple-ecash-mnode-v1" || left || right)`) reproduces the attested `anchor_root`.

*Note on self-contained proofs:* `TokenV1` (`scashA...`) intentionally omits Merkle authentication paths (`896 B`) and `$M$-of-$N$` ML-DSA-65 quorum attestations (`3,309 B` per guardian signature, e.g., `~17.5 KB` raw for `5-of-7`) to keep events compact for Nostr relays and feeds; a single cacheable `1,024`-leaf subtree fetch verifies up to `1,024` tips at once.

### Appendix F: Receiving and Claiming Tips

Recipient clients SHOULD query the relays listed in their `kind:10022` event (falling back to NIP-65 `kind:10002` read relays) filtering by `#p` and their accepted `#u` federation IDs:

```json
{
  "kinds": [9322],
  "#p": ["<my-nostr-pubkey>"],
  "#u": ["<accepted-fed-id-1>", "<accepted-fed-id-2>"],
  "since": 1800000000
}
```

* Filtering by `#u` ensures the recipient client never interacts with unapproved federations.
* Clients SHOULD track successfully claimed notes by nullifier **`nf`** (or commitment **`cm`**) in local wallet storage (or check nullifier state via padded `POST /v1/checkstate` batches per SIP-0002), rather than marking unseen/failed `(fed_id, tree_id, leaf_index)` tuples as processed, so fabricated tips claiming a real leaf position cannot cause the wallet to skip claiming a real tip.
* When claiming multiple pending tips on the same `(fed_id, tree_id)`, clients MAY bundle up to 4 notes (`MAX_SWAP_INPUTS`) into a single `POST /v1/swap` to amortize STARK proving time and swap fees.

## Security and Privacy Considerations

* **Theft Resistance:** Publishing a P2PK-locked `scashA...` token on public relays does **not** allow observers to claim or steal the tip. SIP-0002 binds each spent note's `lock_hash` into the STARK proof (`in_lock_hashes`) and requires a valid SQIsign signature from `receiver_pk` over `spend_digest` before the federation accepts any swap or melt. When `locktime == 0`, not even the sender can reclaim the funds.
* **Attribution & Anti-Replay:** Deriving `secret` via `scruple-ecash-context-v1` with a published `salt` prevents third parties from copying a real `scashA...` token and reposting it under their own pubkey or onto another event to claim credit (when verified via Mode 2 or recipient claim). Deduplicating by `cm` rather than `(fed_id, tree_id, leaf_index)` additionally prevents fabricated notes from shadowing real tips or inflating Mode 1 tallies via altered `leaf_index` values.
* **Offline Display Spoofing Trade-off:** Mode 1 (offline display) does not contact the federation and therefore cannot detect fabricated or already-spent `scashA...` payloads—matching the pragmatic trust trade-off of unverified receipts on Nostr today. Mode 2 provides full cryptographic proof of issuance on demand with zero protocol changes.
* **Claim-Time Observability:** Because `scashA...` carries each note's `secret`, any third-party observer can compute the note's nullifier (`nf = BLAKE3("scruple-ecash-nf-v1" || fed_id || u32_le(tree_id) || cm || secret)`) and query `POST /v1/checkstate` to observe whether and when the recipient claimed the tip. Users who require complete privacy over claim timing SHOULD instead send bearer `scashA...` tokens over [NIP-17](17.md) private direct messages.
* **Anonymous Tipping:** Because SIP-0002 swaps are zero-knowledge (Winterfell FRI STARKs), signing `kind:9322` with a fresh ephemeral Nostr keypair prevents relays, observers, the federation, and the recipient from linking the tip back to the sender's Nostr identity or wallet history.
* **Dedicated SQIsign Receiving Key & Rotation:** Recipients SHOULD derive a dedicated SQIsign keypair exclusively for Nostr tips so their public `pubkey` is not correlated with off-Nostr HTLC swaps or other wallet activity. Storing tip settings in a dedicated replaceable `kind:10022` event (with `pubkey_prev` for rotated keys) prevents unrelated profile editors from clobbering tip settings in `kind:0` and preserves historical tip validation across key rotations.
* **Commitment Tree Sunset:** SIP-0002 commitment trees rotate at 75% capacity (`201,326,592` leaves) and retired trees are pruned after `sunset_unix` (`410 Gone`). Recipients SHOULD sweep incoming tips periodically before tree retirement.

## References

* [SIP-0002: Post-Quantum Federated Scruple eCash](https://github.com/scruple-money/sips/blob/master/sip-0002.md)
* [scruple-mint Reference Implementation (`scruple-cash-core`, `scruple-cash-wallet`)](https://github.com/scruple-money/scruple-mint)
