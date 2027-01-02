NIP-XX
======

Post-Quantum Rotatable Identities and Hybrid Encryption
-------------------------------------------------------

`draft` `optional`

This NIP gives Nostr accounts **key rotation, per-device revocation and a post-quantum (PQ) identity anchor**, plus a PQ encryption key for direct messages. An account's whole key state lives in **one self-authenticating replaceable event**, signed by an offline hash-based root key, and everything works on unmodified NIP-01 relays.

This document specifies Phases 1 and 2 (existing relays) completely enough to implement. Phase 3 (native PQ events) is described only at the architecture level. Test vectors, two reference implementations (Rust and TypeScript), a relay policy plugin, a standalone NIP-85 aggregation service and the measurements quoted below are at <https://github.com/erskingardner/nostr-pq>.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119.

## Motivation

Today a single `secp256k1` keypair does three jobs: it *is* the identity (`npub`), it signs every event (BIP-340), and it encrypts (ECDH in NIP-44 and NIP-59). That leaves two structural gaps:

- **No key rotation.** The `nsec` sits hot in apps, extensions and web clients, and one leak burns the identity and its social graph for good.
- **Post-quantum and cryptanalytic exposure.** Shor's algorithm, or a new classical or AI-found attack, breaks `secp256k1`. Encrypted traffic recorded today can be decrypted later (*harvest now, decrypt later*, HNDL), and once `secp256k1` falls, anyone can impersonate any user and overwrite replaceable events (`kind: 0`, `3`, `10002`, `10050`).

Goals, in priority order: (1) key rotation and per-device compromise recovery; (2) PQ readiness, with protection now where it matters most (HNDL on DMs); (3) algorithm agility; (4) minimal burden on the network and on constrained devices.

Three choices achieve them together:

1. **Separate signing from encryption.** No standardized PQ primitive does both, so an account has signing keys and a separate PQ **Encryption Key** (KEM).
2. **Separate an offline root from rotatable hot keys.** An offline, hash-based **root key** (`slh-dsa-sha2-256s`) authorizes per-device **hot keys** in one replaceable **key-state** event. Hot keys default to today's `schnorr-secp256k1`, with PQ `ml-dsa-*` available now. A stolen device is revoked without losing the identity.
3. **A permanent 32-byte identity hash.** `pq_id` commits to the first root and to a pre-committed chain of standby roots, so it never changes, even when the root itself is replaced, and it fits everywhere a Nostr `pubkey` does.

**Why rotation and PQ belong together.** Moving to PQ already forces a new identifier: an `ml-dsa-44` public key is 1,312 bytes, so keeping 32-byte ids means either carrying the full public key in every event or hashing it and looking up the key behind it. Once an account has that lookup (or any npub-to-PQ binding during the transition), letting it return a list of keys that can change is a small step. Making the id a hash of a single PQ key would force a second identity migration later whenever we want rotation or need to replace a PQ algorithm that weakens. And the link from an npub to its PQ identity has to be made while a secp256k1 signature still proves something.

## Constants

The key-state kind number appears only in this table; everything else refers to `KIND_KEY_STATE`.

| Constant | Value | Meaning |
| --- | --- | --- |
| `KIND_KEY_STATE` | `10203` | Key-state event kind. **Provisional:** collides with a different format from [PR #2434](https://github.com/nostr-protocol/nips/pull/2434) on the live network. |
| `VERSION_TAG` | `nostr-pq/v1` | Value of the key-state `v` tag. |
| `CTX` | `nostr-pq-v1` | FIPS 204 / FIPS 205 context string for every signature in this NIP. |
| `HKDF_SALT` | `nostr-pq-v1` | HKDF salt for every derivation. |
| `CHAIN_END` | 32 zero bytes | Commitment after the last standby root. |
| `MAX_ROOT_EPOCH` | `16` | Maximum standby chain length `N`, and maximum `root_epoch`. |
| `DEFAULT_CHAIN_LEN` | `10` | Recommended `N` at genesis. |
| `MAX_CLASSICAL_EXP` | `31622400` (366 days) | Maximum `exp − created_at` for an active classical hot key. |
| `MAX_HOT_KEYS` | `512` | Maximum number of `hot` tags in one key-state. |
| `MAX_INT` | `9007199254740991` (2⁵³ − 1) | Maximum value of every decimal integer in this NIP. |
| `MIN_RELAY_EVENT_SIZE` | `1048576` (1 MiB) | Smallest event size limit a relay claiming support may enforce. |
| `p` | `0xfffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc2f` | secp256k1 field prime. |
| `n` | `0xfffffffffffffffffffffffffffffffebaaedce6af48a03bbfd25e8cd0364141` | secp256k1 group order. |

## Encodings

- **Hex** (`pubkey`, `id`, `sig`, `pq_id`, the `pq_id` nonce, `next_root`, `home`, `key_id`): lowercase, exactly the field's length (64 characters for 32 bytes, 16 for `key_id`, 2 for the nonce, 128 for `sig`). Uppercase, `0x` prefixes and whitespace MUST be rejected.
- **Base64** (every public key, signature and ciphertext in this NIP's tags, including 32-byte Schnorr keys): MUST be RFC 4648 §4 standard alphabet **with `=` padding**, and canonical. Decoders MUST reject a string that contains anything outside `[A-Za-z0-9+/=]`, whose length isn't a multiple of 4, that doesn't re-encode to itself (this rejects non-zero trailing bits), or whose decoded length isn't exactly the length its algorithm requires.
- **Decimal integers** (`root_epoch`, `seq`, `exp`, `retired_at`, `revoked_at`, both `ks` values): `^(0|[1-9][0-9]*)$`, value ≤ `MAX_INT`. Timestamps are Unix seconds.
- **NIP-01 serialization.** Every hash over an event uses `serialize(pubkey, created_at, kind, tags, content)`: the compact UTF-8 JSON array `[0,pubkey,created_at,kind,tags,content]`, exactly as `JSON.stringify` and `serde_json::to_string` produce it. C0 control characters other than `\b \t \n \f \r` are escaped as `\u00XX` with lowercase hex; `/`, U+007F, U+2028 and U+2029 are not escaped. An event whose strings contain an unpaired UTF-16 surrogate is invalid.

## Algorithms

Long-lived anchors that can't be rotated get maximum PQ security; rotatable, burnable keys get lighter primitives. Every key carries its algorithm, so new ones are added by amendment.

| Wire name | Role | Standard | Public key | Signature / ciphertext | Base64 pk / sig chars | Status |
| --- | --- | --- | ---: | ---: | ---: | --- |
| `slh-dsa-sha2-256s` | root | FIPS 205, pure, `CTX` | 64 B | 29,792 B sig | 88 / 39,724 | required |
| `schnorr-secp256k1` | hot (classical), home | BIP-340 | 32 B (x-only) | 64 B sig | 44 / — (outer `sig`) | required |
| `ml-dsa-44` | hot (PQ) | FIPS 204, pure, `CTX` | 1,312 B | 2,420 B sig | 1,752 / 3,228 | required |
| `ml-dsa-65` | hot (PQ) | FIPS 204, pure, `CTX` | 1,952 B | 3,309 B sig | 2,604 / 4,412 | optional |
| `ml-dsa-87` | hot (PQ) | FIPS 204, pure, `CTX` | 2,592 B | 4,627 B sig | 3,456 / 6,172 | optional |
| `x-wing` | KEM | draft-connolly-cfrg-xwing-kem-11 (ML-KEM-768 + X25519, SHA3-256 combiner) | 1,216 B | 1,120 B ct | 1,624 / — | required for encryption |

- **Required** algorithms MUST be implemented by every verifier of the role. **Optional** ones MAY be implemented. Every verifier MUST still accept them in key-states (lengths are fixed by this table); how events signed with an unimplemented algorithm are reported is in [Verifying an event](#verifying-an-event).
- The **classical** hot algorithm set is `{schnorr-secp256k1}`; every other hot algorithm is post-quantum.
- Algorithm names match `^[a-z0-9-]{1,32}$` and appear in hash inputs as their ASCII bytes.

**Why `slh-dsa-sha2-256s` for the root.** It rests only on SHA-2 (no lattice or elliptic-curve assumption) at NIST Category 5, matching the 256-bit seed. Measured: it signs in 141 ms natively (Apple M4 Max), 0.5–0.7 s in a desktop browser and 0.8–1.1 s on an iPhone 16e, and verifies in 0.2 ms natively and 0.75–1.3 ms in a browser or on the phone. Signing happens only when the key-state changes, on the signer. Browsers without a JIT (Safari in Lockdown Mode) are 20–100× slower: 16–74 s to sign. The real cost is size: `rootsig` is 94% of every key-state, so a client meeting 1,000 new authors fetches about 42 MB. SLH-DSA-SHA2-128s would make key-states 3.3× smaller but sign only 1.5–2.4× faster; this NIP keeps the security margin for the one key that can't be rotated.

**Hot keys.** `schnorr-secp256k1` adds no new primitive and no bytes today. `ml-dsa-44` signs in 134 µs and verifies in 41 µs natively (BIP-340 verifies in 15 µs) and adds 3.3 KB to each event. The optional `ml-dsa-65` signs in 229 µs and verifies in 63 µs; `ml-dsa-87` signs in 251 µs and verifies in 101 µs.

**Implementation tiers.** Verifying key-states needs only SHA-2 and `secp256k1` (SLH-DSA-SHA2 verification is hashing), so constrained devices can do it. Verifying PQ-signed events also needs ML-DSA (and SHAKE). Encryption needs ML-KEM-768, X25519 and SHA-3.

## Framing

Every hash input, HKDF `info` and signed message in this NIP is built with one function. `‖` is byte concatenation; `u32be` / `u64be` are 4- and 8-byte big-endian integers.

```text
enc(x_1, …, x_n) = u32be(len(x_1)) ‖ x_1 ‖ … ‖ u32be(len(x_n)) ‖ x_n
H(label, x_1, …, x_n) = SHA-256(enc(label, x_1, …, x_n))
```

Each `x_i` is a byte string: strings are their ASCII bytes, integers are `u64be`, a single byte is a 1-byte string, and an absent value is the empty string. Labels:

| Label | Used for |
| --- | --- |
| `nostr-pq-v1/pq-seed` | `pq_seed` from a BIP-39 seed |
| `nostr-pq-v1/derive` | `derive()` |
| `nostr-pq-v1/next-root` | standby root chain |
| `nostr-pq-v1/pq-id` | `pq_id` |
| `nostr-pq-v1/key-id` | `key_id` |
| `nostr-pq-v1/sig` | `rootsig` and `pqsig` messages |

## Keys and Custody

**PQ keys MUST NOT be derived from an `nsec`** or any secp256k1 secret: whoever recovers the `nsec` from the `npub` would derive the PQ keys too.

### `pq_seed`

`pq_seed` is 32 bytes, obtained in one of two ways:

1. **Sibling of a NIP-06 mnemonic** (24 words only; 12- to 21-word mnemonics MUST be refused, as 128-bit entropy is too weak under Grover). The mnemonic MUST be canonical (lowercase English BIP-39 words separated by single spaces); the passphrase is NFKD-normalized and is the same one NIP-06 uses. With `bip39_seed` the 64-byte BIP-39 seed:
   ```text
   pq_seed = HKDF-SHA512(ikm = bip39_seed, salt = HKDF_SALT, info = enc("nostr-pq-v1/pq-seed"), L = 32)
   ```
   NIP-06 derives the `nsec` from the same seed through BIP-32, so neither key reveals the other.
2. **Fresh:** 32 bytes from a CSPRNG. Users with a raw `nsec` or a 12-word mnemonic keep their `nsec` and back up `pq_seed` separately.

### `derive()`

```text
derive(seed, purpose, index, alg, out_len) =
    HKDF-SHA512(ikm = seed, salt = HKDF_SALT, info = enc("nostr-pq-v1/derive", purpose, u64be(index), alg), L = out_len)
```

| Key | Call | How the output is used |
| --- | --- | --- |
| Root `R_j` | `derive(seed, "root", j, "slh-dsa-sha2-256s", 96)` | `SK.seed ‖ SK.prf ‖ PK.seed` (32 bytes each) passed to FIPS 205 `slh_keygen_internal` |
| Encryption Key `KEM_k` | `derive(pq_seed, "kem", k, "x-wing", 32)` | the X-Wing decapsulation key seed |
| Home key `Host_k` | `derive(pq_seed, "host", k, "schnorr-secp256k1", 32)` | a big-endian secp256k1 secret key; if it is 0 or ≥ `n`, skip to the next `k` |

- For roots, `seed` is `pq_seed`. A user who wants recovery even from theft of `pq_seed` derives `R_0` from `pq_seed` and the standbys `R_1 … R_N` from a separate offline 32-byte **standby seed**. Whoever holds the seed(s) holds every standby, so backing up the seed(s) covers every future rotation.
- `Host_k` is only for accounts with no existing npub to use as home. A classical key derived from the PQ seed is harmless; the reverse direction is what's forbidden.
- `KEM_k` increments only on Encryption Key compromise or algorithm change. Restoring from the seed re-derives `KEM_0 … KEM_k` to decrypt old messages.

**Hot keys are never derived.** Each device generates its own: for `schnorr-secp256k1`, 32 CSPRNG bytes (retried until a valid secret key); for `ml-dsa-*`, a 32-byte CSPRNG seed `ξ` passed to FIPS 204 `ML-DSA.KeyGen_internal`, which the device SHOULD store. Only the public key leaves the device.

### Custody and signer apps

- `pq_seed` and the standby seed stay **offline**. A signer app (Amber/NIP-55, NIP-46 bunkers, Clave, home-server signers) holds only the current root's 96-byte derived seed and the home key, and MUST NOT hold `pq_seed` or any standby. A thief who takes the signer can publish states in the current epoch but can't rotate; the owner's rotation, made from the offline seed, wins for every verifier that sees it.
- The signer gives devices only what they need: their own hot key stays on the device, and the current `KEM_k` secret is handed to devices that decrypt.
- Companion NIP-46 / NIP-55 work SHOULD add RPCs for authorizing and renewing hot keys (names TBD). Mandatory expiry deliberately nudges users toward signer apps that own the root.

## Identity

### Standby root chain

At genesis the owner picks a chain length `N` (`1 ≤ N ≤ MAX_ROOT_EPOCH`, default `DEFAULT_CHAIN_LEN`) and derives roots `R_0 … R_N`, each an `(alg, pk)` pair with `pk` the raw public key. `R_0` is the first active root; `R_1 … R_N` are standbys, used in order. Commitments are hashed from the end:

```text
next_N = CHAIN_END
next_j = H("nostr-pq-v1/next-root", alg_{j+1}, pk_{j+1}, next_{j+1})    for j = N−1 … 0
```

`next_0` commits to every standby, so the whole chain is fixed by `pq_id` at genesis: holding the current root never lets anyone redirect a rotation to a root of their own. Unused standbys never appear on the wire. The chain is mandatory.

*Trade-offs:* the root algorithm sequence is fixed at genesis, so changing root algorithms means a new identity; and an identity can rotate at most `N` times.

### `pq_id`

```text
pq_id = H("nostr-pq-v1/pq-id", [nonce], alg_0, pk_0, next_0)
```

`[nonce]` is a 1-byte string: the **smallest** value in `0x00 … 0xff` for which `pq_id` is **off the secp256k1 curve**:

```text
is_off_secp256k1(b) = (x ≥ p) or ((x³ + 7)^((p−1)/2) mod p = p − 1)      where x = big-endian integer of b
```

This holds exactly when BIP-340 `lift_x` fails. About half of all 32-byte values are valid secp256k1 x-coordinates with a private key behind them; if `pq_id` were one, whoever breaks secp256k1 could sign classical events (`kind: 0` overwrites, `kind: 5` deletions, `kind: 62` vanish requests) under `pubkey = pq_id`. An off-curve value has no private key at all, so classical keys and PQ identities occupy disjoint halves of the 32-byte space. It costs about two hashes at genesis (the same construction as Solana program-derived addresses; adopted from [PR #2575](https://github.com/nostr-protocol/nips/pull/2575)). Requiring the smallest nonce makes restoring from the seed reproduce the same `pq_id`.

- `pq_id` never changes, across hot-key changes and root rotations.
- It MUST NOT be shown as `npub1…`; it gets its own all-letter NIP-19 prefix (see [Open Questions](#open-questions)).
- SHA-256 is the one primitive that can never be rotated under a `pq_id`; its ~2¹²⁸ second-preimage resistance under Grover is what matters. 32 bytes, not fewer: shorter values become brute-forceable.

### Checking an identity

A key-state at epoch `e` reveals `R_0 … R_{e−1}` (`past_root` tags), the current root `R_e` (`root`) and `next_e` (`next_root`). The verifier hashes back up the chain:

```text
c = next_e
for j = e down to 1:  c = H("nostr-pq-v1/next-root", R_j.alg, R_j.pk, c)
next_0 = c
```

and then MUST check, in this order: `H("nostr-pq-v1/pq-id", [nonce], R_0.alg, R_0.pk, next_0) == pq_id`; `is_off_secp256k1(pq_id)`; and that `is_off_secp256k1` is **false** for `H("nostr-pq-v1/pq-id", [i], R_0.alg, R_0.pk, next_0)` for every `i < nonce`.

## `key_id`

```text
key_id = H("nostr-pq-v1/key-id", alg, pk)[0:8]
```

`pk` is the raw public key. On the wire `key_id` is 16 hex characters. It is never stored in the key-state (verifiers compute it); it names a hot key in `pqsig` tags and orders the `hot` tags. It is a lookup hint only: signatures are always verified against the full public key. A producer whose new key's `key_id` equals one already listed generates another key.

## Key-State Event

An account's entire key state is one replaceable event of kind `KIND_KEY_STATE`. It is authenticated by `rootsig` and `pq_id`, not by its outer signature, so copies of it can be hosted anywhere.

### Envelope

- `pubkey`: the `home` key for the canonical copy; any secp256k1 key for a mirror (see [Home, mirrors and bindings](#home-mirrors-and-bindings)).
- `created_at`: the authorization time of this state, and the reference time for `exp` limits.
- `content`: `""`.
- `sig`: the normal NIP-01 BIP-340 signature by `pubkey`.

### Tags

Tags MUST appear in exactly this order, with exactly these element counts. Any other tag (including NIP-31 `alt`), order, count, or non-canonical encoding MUST be rejected: an ignored unknown tag could carry a security rule that old verifiers silently drop, so extensions change `VERSION_TAG`.

| Tag | Count | Rules |
| --- | --- | --- |
| `["v", "nostr-pq/v1"]` | 1 | |
| `["Q", <hex 32: pq_id>, <hex 1: nonce>]` | 1 | one letter, so relays index it |
| `["root_epoch", <dec e>]` | 1 | `e ≤ MAX_ROOT_EPOCH` |
| `["seq", <dec>]` | 1 | |
| `["past_root", <alg>, <b64 pk>]` | exactly `e` | `R_0 … R_{e−1}` in order; the first is the genesis root |
| `["root", <alg>, <b64 pk>]` | 1 | the current root `R_e` |
| `["next_root", <hex 32>]` | 1 | `next_e`; `CHAIN_END` when no standby remains |
| `["home", <hex 32>]` | 1 | the home key; MUST be a valid x-only point |
| `["kem", <alg>, <b64 pk>]` | 0 or 1 | the Encryption Key |
| `["hot_min", "ml-dsa-44"]` | 0 or 1 | PQ-only signing: no active classical hot keys |
| `["hot", <alg>, <b64 pk>, <status>, <dec time>?]` | 0 … `MAX_HOT_KEYS` | sorted by computed `key_id`, strictly ascending (so no duplicates) |
| `["rootsig", <b64 sig>]` | 1, last | signed by the current root with its algorithm |

Root algorithms: `slh-dsa-sha2-256s`. A key-state MUST NOT contain `pqsig`: `rootsig` already authenticates it.

### Hot keys

`["hot", alg, b64(pk), status, time?]`, with the element count 5 when `time` is present and 4 when absent. A Schnorr `pk` MUST be a valid x-only point.

| `status` | `time` | Constraint |
| --- | --- | --- |
| `active` | `exp`: REQUIRED for classical algorithms, OPTIONAL for PQ | classical: `exp − created_at ≤ MAX_CLASSICAL_EXP` |
| `retired` | `retired_at`: REQUIRED | `retired_at ≤ created_at` |
| `revoked` | `revoked_at`: REQUIRED | `revoked_at ≤ created_at` |

- **`retired`** means a key was cleanly wiped. Retired entries SHOULD stay for as long as their history matters and MAY be dropped. Dropping one makes that key's old events invalid (verifiers can no longer find the key), and if it was a home key that the state no longer names as `home`, the key is no longer [bound](#home-mirrors-and-bindings) to the identity.
- **`revoked`** means it may be in a thief's hands. Revoked entries MUST stay in every later state with the same algorithm and key and a `revoked_at` no later than before; they never return to `active` or `retired`. (Moving `revoked_at` later would re-validate a thief's events in between.)
- With `hot_min` present, no `active` entry may be classical.
- **Sunset.** Verifiers are configured with an optional sunset time per classical algorithm (date TBD; see [Open Questions](#open-questions)). A state with `created_at ≥ sunset[alg]` may not have `active` entries of `alg`.
- An existing user's npub is listed as a `schnorr-secp256k1` hot key, and is normally also the home key.

The **end of validity** of an entry `K` is

```text
T_end(K) = min( K.exp (if active and present), K.retired_at, K.revoked_at, sunset[K.alg] (if classical and configured) )
```

or `+∞` if none apply.

### Example

```json
{
  "kind": <KIND_KEY_STATE>,
  "pubkey": "<hex: home key>",
  "created_at": 1796292000,
  "tags": [
    ["v", "nostr-pq/v1"],
    ["Q", "<hex 32: pq_id>", "01"],
    ["root_epoch", "1"],
    ["seq", "7"],
    ["past_root", "slh-dsa-sha2-256s", "<b64 64 B>"],
    ["root", "slh-dsa-sha2-256s", "<b64 64 B>"],
    ["next_root", "<hex 32>"],
    ["home", "<hex 32>"],
    ["kem", "x-wing", "<b64 1,216 B>"],
    ["hot", "schnorr-secp256k1", "<b64 32 B>", "active", "1827828000"],
    ["hot", "ml-dsa-44", "<b64 1,312 B>", "active"],
    ["hot", "schnorr-secp256k1", "<b64 32 B>", "revoked", "1796200000"],
    ["rootsig", "<b64 29,792 B>"]
  ],
  "content": "",
  "id": "<hex>",
  "sig": "<hex: BIP-340 by the home key>"
}
```

**Sizes (measured).** A state with one Schnorr hot key and an X-Wing key is 42,231 bytes, 39,739 of them `rootsig`. Each Schnorr hot entry adds 97 bytes, each `ml-dsa-44` entry 1,784, and each rotation (`past_root`) 125. Three Schnorr devices come to 42.4 KB and 30 to 45.0 KB; three `ml-dsa-44` devices to 47.5 KB and 30 to 95.7 KB. An `ml-dsa-65` entry adds 2,636 bytes and an `ml-dsa-87` entry 3,488. The largest state the limits allow (512 hot keys at epoch 16) is 957,543 bytes with `ml-dsa-44` keys, 1,393,767 with `ml-dsa-65` and 1,829,991 with `ml-dsa-87`.

### Home, mirrors and bindings

- **Home.** The `home` tag names one secp256k1 key. The owner publishes every state under it: the **canonical copy**, found with `{"kinds": [KIND_KEY_STATE], "authors": [home]}`. For existing users, home is their existing npub; for new accounts, `Host_0`. Home has no signing authority; it need not be a hot key and keeps working after `hot_min`.
- **Mirrors.** Copies MAY be published under other keys or hosted elsewhere (`.well-known`, Blossom). Mirrors normally reuse the home copy's tags verbatim. They are backups and bind nothing.
- **Moving home.** A new state MAY name a different home, for example after a signer holding both root and home key is stolen. The owner SHOULD keep publishing new states under the previous home too, for as long as they hold its key, and SHOULD anchor the first state published under the new home (see [OpenTimestamps anchoring](#opentimestamps-anchoring)).
- **Bindings.** A **home copy** of `X` under `k` is a valid key-state of `X`, of any `(root_epoch, seq)`, with `pubkey == home == k`. It carries both sides' consent: `rootsig` names `k`, and the outer `sig` is `k` agreeing. A secp256k1 key `k` is **bound** to `X` when:
  1. the verifier holds a home copy of `X` under `k`, and, after the classical sunset (`sunset[schnorr-secp256k1]` is configured and `now ≥` it), one that is [`anchored_before`](#verifying-an-event) the sunset; and
  2. `X`'s current state still names `k`, as `home` or as a `schnorr-secp256k1` hot key of any status.

  Without `k`'s half, anyone could publish an identity naming someone else's npub as home and claim, or revoke, that npub's events. After a secp256k1 break that half could be forged, which is why the sunset requires an anchor. A binding outlives a move of home: a stolen npub is `revoked`, revoked entries never leave the state, so the npub stays bound and its thief can't escape the revocation by omitting tags. To release a key on purpose, move home and drop its `retired` entry.
- **Conflicting claims.** If several identities meet both conditions for `k`, `k` is bound to the one with the **earliest claim**. A claim's time is the earliest the verifier can prove for any home copy of that identity under `k`: the Bitcoin block time of an OpenTimestamps attestation, or the time the verifier itself first received the copy. Equal times go to the smallest `pq_id` (byte order). This normally means the npub was stolen and the thief made an identity of their own, so clients MUST warn about it. Ordering by `pq_id` alone would let the thief grind a smaller one in about two tries.

### OpenTimestamps anchoring

Owners SHOULD anchor the home copy of their first state with OpenTimestamps, using NIP-03's signature-bound v2 digest `SHA-256("nostr-ots-v2" ‖ id ‖ sig)` ([PR #2569](https://github.com/nostr-protocol/nips/pull/2569)), and keep the attestation available. An anchored home copy proves the npub consented to this identity while secp256k1 was intact; it also fixes the owner's claim to the npub ahead of any later thief's, and after the classical sunset a key isn't bound without one (see [Bindings](#home-mirrors-and-bindings)). This is one stamp at setup, not one per event. Home is a replaceable slot, so owners SHOULD also keep the anchored event itself and host it elsewhere. The anchor covers only the home key it was published under, so after moving home, owners SHOULD also anchor the first state published under the new home; otherwise the new home is no longer bound after the sunset.

## Signing Transcripts

`rootsig` and `pqsig` live inside `tags`, so neither can sign the final event `id`. For an event `E` and purpose `P` (`root` for `rootsig`, `hot` for `pqsig`):

```text
tags'   = E.tags without any tag named "rootsig" or "pqsig" (order of the rest preserved)
subject = pq_id (hex)  if P = root
          E.pubkey     if P = hot
D       = SHA-256(serialize(subject, E.created_at, E.kind, tags', E.content))
M       = enc("nostr-pq-v1/sig", P, alg, key_id, D)
sig     = Sign(sk, M, ctx = CTX)      (FIPS 205 slh_sign / FIPS 204 ML-DSA.Sign, pure mode)
```

`alg` is the signing key's algorithm (the current root's for `rootsig`, the hot key's for `pqsig`). `key_id` is the hot key's 8 raw bytes for `pqsig` and the empty string for `rootsig`.

- `rootsig` signs `pq_id` in place of the outer `pubkey`, so one root signature (~30 KB) serves the home copy and every mirror, and it is already the form a Phase 3 event would sign.
- `pqsig` binds the real `E.pubkey`, so a PQ-signed event can't be re-wrapped under another outer key.
- For `rootsig`, `D` is the **state digest**. Two copies of the same state have the same state digest even when their `id`, `sig` or (with hedged signing) `rootsig` differ.
- Each of `rootsig` and `pqsig` MUST be the last tag of its event, and no event carries both.
- **Order:** build the event without the signature tag, compute `M`, sign, append the tag, then compute `id` and the outer BIP-340 `sig`.
- Signers MUST use hedged signing (fresh randomness for SLH-DSA, ML-DSA and BIP-340); verifiers MUST NOT assume deterministic signatures.
- **Signer state.** A signer MUST NOT sign two different states with the same `(root_epoch, seq)`. To re-publish, re-send the identical event. Signers SHOULD record the last signed `(root_epoch, seq)` before releasing a signature: a violation looks exactly like root theft and only a rotation clears it.

## Verifying a Key-State

### Stateless validity

A key-state `S` is valid when all of the following hold. Implementations MAY check in any order (cheap checks first is sensible: everything but the last step is cheap); the test vectors use the order below and also name a reason code per failure.

1. **NIP-01:** `S` is a JSON object with string `id`, `pubkey`, `sig` and `content`, integer `created_at` in `0 … MAX_INT`, integer `kind` in `0 … 65535`, and `tags` an array of non-empty arrays of strings, with no unpaired surrogates. These bounds are normative because values outside them serialize differently across languages. Verifiers SHOULD also reject unknown or repeated keys and integers written with a sign, fraction or exponent. `id` is canonical and matches the serialization; `pubkey` is a valid x-only point; `sig` verifies.
2. `kind == KIND_KEY_STATE` and `content == ""`.
3. The tags follow [Tags](#tags) exactly: names, order, counts and element counts, then each value's encoding and allowed algorithm, with the number of `past_root` tags equal to `root_epoch` and `home` a valid x-only point.
4. Each hot entry, in order: a Schnorr key is a valid point; its `key_id` is greater than the previous entry's; its status and time follow [Hot keys](#hot-keys), including `hot_min` and sunset.
5. The identity checks in [Checking an identity](#checking-an-identity).
6. `rootsig` verifies under `R_e` with `P = root`.

### Accepting states

A verifier keeps, per `pq_id`: the **current state** `C` (its `(root_epoch, seq)`, state digest, revoked entries and `home`), at most one **tainted epoch**, and a record of every [home copy](#home-mirrors-and-bindings) it has seen, including copies S3–S5 don't adopt (older, forked, or dropping a revocation). For each, the key, the event's `id` and `sig`, and the time first received are enough. States are ordered by `(root_epoch, seq)` lexicographically, so a higher `root_epoch` wins regardless of `seq`; `created_at` plays no part. For every candidate `S`, from any source:

- **S1.** If `S` is not valid: reject it. `C` is unchanged; a junk copy means the state is unavailable there, not that it changed.
- **S2.** If there is no `C`: accept.
- **S3.** If `(S.e, S.seq) < (C.e, C.seq)`: ignore it (downgrade).
- **S4.** If `(S.e, S.seq) == (C.e, C.seq)`: if the state digests are equal, it is a duplicate. Otherwise it is a **fork**: keep `C`, mark epoch `C.e` tainted, and keep both states as evidence.
- **S5.** If `(S.e, S.seq) > (C.e, C.seq)`: every revoked entry of `C` must appear in `S` as revoked with the same algorithm and key and a `revoked_at` no later than in `C`, else reject `S`. Otherwise accept, and clear the taint if `S.e` is above the tainted epoch.

A **fork** means the current root is in two hands, and no later state in the same epoch can show which is the owner's. While an epoch is tainted, the verifier MUST warn about the identity and defer high-value actions (encrypting to its KEM key, trusting newly added hot keys) until it accepts a state with a **higher `root_epoch`**.

To catch withheld states and forks, clients SHOULD check at least two independent sources (the home named in the event, the home named inside any copy found, mirrors, `.well-known`, Blossom) and feed every copy through S1–S5. To avoid downloading the same ~42 KB state twice on cold start, a client MAY query the second source with `since` set to the accepted state's `created_at + 1` (fetching a full copy only when something newer exists), noting that `since` alone won't surface a conflicting state with an older `created_at`.

### Freshness (`ks`)

Daily events MAY carry `["ks", "<root_epoch>", "<seq>"]` (both canonical decimals). If a well-formed `ks` names a pair above `C`, the verifier marks `C` stale and SHOULD refetch. Malformed `ks` tags are ignored, and `ks` is never a reason to reject an event. The owner's own events thereby advertise new states, including revocations an attacker would rather hide.

## Daily Events

In Phases 1–2 every event is an ordinary NIP-01 event with a valid outer BIP-340 signature, so unmodified relays and clients accept it. Each device signs with its own key in `pubkey`, and upgraded clients group devices' events under the identity. (Signing only with the existing npub is the special case of one hot key.)

### Tags

- `["Q", <hex 32: pq_id>, <hex 32: home>]`: attributes the event to `pq_id` and points at the canonical key-state copy. At most one; `pq_id` MUST be off-curve and `home` a valid x-only point. Relays index single-letter tags, so `{"#Q": [pq_id]}` finds an identity's tagged events from every device, including devices whose carrier key is listed nowhere.
- `["ks", "<e>", "<seq>"]`: optional freshness hint.
- `["pqsig", <hex key_id>, <b64 sig>]`: a PQ signature by the hot key with that `key_id`, using that key's algorithm. At most one, it MUST be the last tag, and it requires a `Q` tag. Key-states and `rootsig` never appear on daily events.

```json
{
  "kind": 1,
  "pubkey": "<hex: device's carrier key>",
  "created_at": 1796300000,
  "tags": [
    ["Q", "<hex 32: pq_id>", "<hex 32: home>"],
    ["ks", "1", "7"],
    ["pqsig", "<hex 8 B: key_id>", "<b64 2,420 B>"]
  ],
  "content": "gm",
  "id": "<hex>",
  "sig": "<hex: BIP-340 by the carrier key>"
}
```

A Schnorr device's event is the same without `pqsig`, with the device's hot key in `pubkey`. Sizes for a short note: 344 bytes plain, 483 with a `Q` tag, and with a `pqsig` 3,743 (`ml-dsa-44`), 4,927 (`ml-dsa-65`) or 6,687 (`ml-dsa-87`).

### Carrier keys

An event authorized by `pqsig` still needs a valid outer signature for legacy relays. Its outer key is a **carrier**: any secp256k1 key the device holds. A carrier has no authority, need not appear in the key-state, and is never consulted for authorization. Devices SHOULD use their own former `schnorr-secp256k1` hot key as carrier, so legacy clients keep showing their events under the npub followers know; a device with no former key uses a fresh key. Devices SHOULD NOT use the home key as carrier, which would put it on every device.

### Attribution

An event `E` is attributed to identity `X` if:

1. `E` carries `["Q", X, …]`; or
2. `E` carries no `Q` tag and no `pqsig`, `E.pubkey` is [bound](#home-mirrors-and-bindings) to `X`, and `X`'s current state `C` lists `E.pubkey` as a `schnorr-secp256k1` hot key (any status). This covers an existing npub's past and present events, including a thief's after the npub is revoked.

Other device keys must tag their events. An unattributed event is not a PQ event; clients handle it as today.

### Verifying an event

Given `E`, the verifier's state, `now`, the `sunset` map and the anchor oracle, the outcome is one of `valid`, `valid_historical`, `unverified`, `unsupported`, `need_state`, `not_pq` or `invalid`, plus two flags once `X` is known: **stale** (from `ks`) and **tainted** (from forks).

1. **NIP-01 validity**, as for key-states. An event of kind `KIND_KEY_STATE` is invalid here; key-states are handled above.
2. **Tags** follow [Tags](#tags-1): no `rootsig`; at most one well-formed `Q`; at most one `pqsig`, last, with a `Q` tag, a 16-hex `key_id` and canonical base64.
3. **Attribution:** none → `not_pq`. No accepted state for `X` → `need_state`.
4. **The key `K`:**
   - **`pqsig` path:** `K` is the hot entry whose computed `key_id` matches (else invalid); `K.alg` MUST be post-quantum (else invalid). If the verifier doesn't implement `K.alg` (an optional algorithm), the outcome is `unsupported`. Otherwise the signature MUST have `K.alg`'s length and verify under `K.pk` over `M` with `P = hot` (else invalid). An event with a bad `pqsig` MUST NOT fall back to the Schnorr path: that would let anyone who strips `pqsig` and forges secp256k1 downgrade it.
   - **Schnorr path** (no `pqsig`): `K` is the `schnorr-secp256k1` hot entry whose key equals `E.pubkey` (else invalid). The outer `sig` is the hot-key signature.
5. **Time:**
   - `E.created_at ≥ T_end(K)` → invalid;
   - else `K` is `active` and `now < T_end(K)` → `valid`;
   - else the key is no longer live and the event claims an earlier time. There is **reason for doubt** if `K` is `revoked` (a thief may hold it), or `K.alg` is classical and `now ≥ sunset[K.alg]` (classical signatures are presumed forgeable). With reason for doubt the event is `valid_historical` if anchored before `T_end(K)` and `unverified` otherwise; without it, `valid_historical`.

`unverified` is not `invalid`: it means the event can't be shown to predate its key's end of validity. Requiring anchors for every expired or retired key would make nearly all of today's history unverified, so anchors are needed only where there is reason for doubt. `unsupported` means the verifier can't check the algorithm; clients SHOULD show such events as unverified rather than hide them. Clients MAY show events from recently expired, unrevoked keys with a warning; that is display policy.

**Anchors.** `anchored_before(E, t)` is true when there is a valid OpenTimestamps attestation of `E`'s NIP-03 v2 digest whose Bitcoin block time is before `t`, or when the verifier itself received `E` before `t` by its own clock and kept a record of it. The second case needs no OpenTimestamps: a client or relay that already held a post before its key was stolen keeps trusting it. It MUST rest on the verifier's own record, never on `created_at` or someone else's word.

## Resolving Keys to Identities

Follows, mutes and web-of-trust scores name a secp256k1 key today. The key-state is the point where they aggregate: upgraded clients and services resolve the key to its identity, so what others have attached to an npub covers every key the identity uses, now or later, and survives losing any of them.

- **Resolving.** A reference to `k` (a `p` tag, for example) means `X` if `k` is [bound](#home-mirrors-and-bindings) to `X`, and means just `k` otherwise. A reference to an off-curve value is a `pq_id` itself. Device and carrier keys are not bound: their events name the identity in `Q`.
- **Referring.** When a user follows, mutes, mentions, replies to or zaps the author of an event attributed to `X`, clients SHOULD put `X`'s `home` in the `p` tag, not the device or carrier key that signed the event. Legacy clients will still name the signing key, so the owner's clients SHOULD watch `#p` for home and for every key their devices sign with.
- **Lists.** In follow lists (`kind: 3`), mute lists (`kind: 10000`) and follow sets (`kind: 30000`), clients SHOULD record the identity as a fifth element: `["p", <key>, <relay>, <petname>, <pq_id>]`, with `""` for unused elements. `<key>` is for legacy clients: the home if it is also a hot key (an existing npub), otherwise the key that signed the event the user acted on. Legacy clients keep using it; upgraded clients use `pq_id`, which takes precedence and pins the identity the user meant even if the npub is later stolen. If a legacy client drops the element, upgraded clients resolve the key and add it back. When that key is revoked or retired, clients SHOULD replace it at the next write.
- **Follows.** Following `X` means following all its keys: clients query `{"#Q": [pq_id]}` plus `{"authors": [<every key bound to X>]}` for untagged events. Follower counts count identities on both sides, so someone who follows two keys of `X`, or follows `X` from two devices, counts once.
- **Mutes.** A mute of `X` covers every event attributed to `X`, including from keys added later, so rotating keys doesn't evade it. Revoking a muted key doesn't lift the mute either; clients SHOULD tell the user about the revocation, in case they muted a thief.
- **Scores.** Scores attach to `pq_id`. Only `valid` and `valid_historical` events count towards them, so a stolen key stops earning at its `revoked_at` while the identity keeps its standing. Providers SHOULD publish [NIP-85](85.md) assertions with `pq_id` as the subject (and MAY duplicate them under `home` for legacy clients). How to weigh reports against events a revocation disowns is provider policy, because an owner can backdate `revoked_at`.
- **Replaceable events.** For each `(pq_id, kind)`, or `(pq_id, kind, d)` for addressable kinds, the current version is the one with the highest `created_at` among `valid` and `valid_historical` events attributed to the identity, with NIP-01's lowest-`id` tie-break. Key-states are excluded. Clients MUST resolve the current version across all devices before editing it, or they will overwrite another device's changes.

Anyone can put someone else's `pq_id` in a `Q` tag. Such events are `invalid` and clients drop them, but on relays that don't run the [optional policy](#relays) they can crowd a query's `limit`. Clients SHOULD page past them, and MAY also query the Schnorr hot keys in the key-state by `authors`. Services MAY do the aggregation for clients: key-states and events are self-authenticating, so a service can withhold them but not forge them.

## Expiry, Renewal and Sunset

Nostr has no global consensus, so there is no global kill switch. Classical hot keys are bounded by three local, time-based rules:

1. **Mandatory `exp`.** Every active classical hot key carries `exp`, at most 366 days after the state's `created_at` (the only root-signed authorization time). Active classical keys SHOULD share one `exp`, so one renewal covers every device. If secp256k1 breaks, a forger can use a classical key only until its `exp`; they can't extend it, because the root is post-quantum.
2. **`hot_min`.** A user opts into PQ-only signing by publishing a state with `["hot_min", "ml-dsa-44"]`, in which every classical key is `retired` or `revoked`. No separate time is needed: each classical key's `retired_at` / `revoked_at` ends its validity. An owner going PQ-only because they doubt secp256k1 SHOULD mark classical keys `revoked`, not `retired`, so their unanchored history needs proof.
3. **Sunset.** The spec will set a date after which classical hot keys can't be authorized and classical signatures are presumed forgeable (TBD). Clients enforce it locally, the way browsers retired SHA-1 certificates; later amendments can move it.

**Renewal.** The root publishes a new state with `seq + 1`, a `created_at` strictly greater than the previous state's (so legacy relays replace it), the same hot keys and extended `exp` values: one root signature for every device. Any other update (adding or revoking a device, changing the KEM key) SHOULD extend `exp` at the same time. If renewal lapses, new events from expired keys are rejected, but `pq_id` is unaffected; a late renewal restores operation. Clients SHOULD warn users 2–4 weeks before `exp`.

## Producing States

- **Genesis.** Obtain `pq_seed`; derive `R_0 … R_N` (standbys optionally from a standby seed); compute the chain and `pq_id` with the minimal nonce; choose the home key (the existing npub, or `Host_0`). Publish a `seq = 0` state under home that lists the existing npub, if any, as an active Schnorr hot key, and SHOULD anchor it. Keep `pq_seed` and the standby seed offline; the signer holds `R_0`'s derived seed and the home key. With the default chain of 10, genesis takes about 0.1 s natively and 1.4 s in a phone browser.
- **Add, renew, retire, revoke, `hot_min`, KEM change.** Build the new state with `seq + 1` and a strictly greater `created_at`, sign `rootsig` with the current root, and publish under home (and mirrors).
- **Stolen device.** Publish `seq + 1` with its key `revoked` and `revoked_at` set to when it was lost. The identity and its followers are intact for upgraded clients; legacy clients keep following the stolen key if it was the npub. Posts from that key stay `valid_historical` where they are anchored or the verifier already held them, and are `unverified` elsewhere. Owners SHOULD re-sign their current profile, follow list and other replaceable events with another hot key.
- **Root rotation `e → e+1`** (requires `next_root ≠ CHAIN_END`). From the offline seed, re-derive `R_{e+1}` and `next_{e+1}`. Move `R_e` into a new `past_root` tag; set `root = R_{e+1}`, `next_root = next_{e+1}` and `root_epoch = e+1`; `seq` SHOULD keep increasing. Sign with `R_{e+1}`. A thief holding `R_e` can't do this, because they lack `R_{e+1}`. If a signer was compromised, the same state SHOULD move `home` to a fresh key (for example the next `Host_k`) and revoke every hot key the signer held.
- **Moving to PQ-only.** Authorize an `ml-dsa-*` key on each device, then publish a state with `hot_min` in which every classical key is retired or revoked. Devices keep their old Schnorr key as carrier and add `Q` and `pqsig` tags.
- **Restoring after losing every device.** Re-derive everything from the seed, fetch the latest state for its epoch, `seq` and revocations, revoke the lost devices and authorize new ones. If the latest state can't be found, rotate to the next standby: a higher epoch wins without knowing the old `seq`.

## Relays

**Size floor.** Relays claiming support for this NIP MUST accept events of at least `MIN_RELAY_EVENT_SIZE` bytes of serialized JSON, and WebSocket messages large enough to carry them, and SHOULD advertise their limits in NIP-11. Key and signature payloads never go in single-letter tags (strfry limits single-letter tag values to 1,024 bytes). Default limits today, from source:

| Relay | Max event | Typical state (42 KB) | 30 `ml-dsa-44` keys (96 KB) | 512 `ml-dsa-44` keys (958 KB) |
| --- | --- | :---: | :---: | :---: |
| strfry | 65,536 B (`events.maxEventSize`) | yes | no | no |
| nostr-rs-relay | 262,144 B, whole `EVENT` message | yes | yes | no |
| khatru | 512,000 B WebSocket message | yes | yes | no |
| wok | 1 MiB | yes | yes | yes |

So typical accounts work on every relay today, but moving devices to `ml-dsa-*` needs strfry operators to raise `maxEventSize`. The floor covers every `ml-dsa-44` state the limits allow. States with hundreds of `ml-dsa-65` / `ml-dsa-87` keys can exceed it and reach only relays with larger limits; relays SHOULD raise their limits as accounts grow.

**Optional policy for upgraded relays.** A relay MAY run the verifier with its own clock and keep a current state per `pq_id` across all hosting keys:

- Key-states: reject invalid ones (this blocks junk overwrites by anyone who has broken a hosting key); reject downgrades below the relay's current state even with a newer `created_at`; reject a fork (same `(root_epoch, seq)`, different state digest) or a dropped revocation, keeping the first state seen; otherwise accept, with normal replaceable semantics per `(pubkey, kind)`.
- Daily events: reject `invalid` and `unverified` outcomes; accept `valid` and `valid_historical`; accept `need_state` and `unsupported` by default (or reject them under a stricter policy); handle `not_pq` as today.
- Revocation cleanup: when an accepted state revokes a key (or moves `revoked_at` earlier), an upgraded relay SHOULD re-evaluate stored events attributed to that identity and stop serving any that are now `invalid` or `unverified` (counting its own receipt time for `anchored_before`).
- Verification DoS: relays and clients MUST run cheap checks (outer BIP-340 signature, tag layout, known `key_id` lookup, `created_at < T_end(K)`) before PQ signature verification, and relays SHOULD rate-limit invalid key-state submissions and unknown-`pq_id` traffic.
- Strict-relay advertisement: a relay that enforces this policy on every `Q`-tagged event it serves (not serving `need_state` events without first verifying them, and running revocation cleanup) SHOULD advertise that guarantee in NIP-11 (field name TBD).

## Fetching Key-States Efficiently

Verifying a key-state is cheap (0.32 ms natively; 1.1–2.9 ms in a desktop browser; 1.8–2.6 ms on an iPhone 16e), but each is about 42 KB, almost all `rootsig`, and SLH-DSA signatures don't compress. A fresh client following 1,000 PQ accounts fetches about 42 MB (17 s at 20 Mbit/s) and verifies them in 0.3 s (Rust) to 3.5 s (TypeScript) on one core.

**Who checks what.** Phones do not have to download and verify every stranger's key-state in a 500-reply thread. Servers (relays and indexers) have the bandwidth and uptime to carry the bulk state — 100,000 identities is ~4.2 GB of key-states and ~30 s of one-core verification once — while clients keep direct verification where impersonation hurts most:

| Scope | Who verifies key-state | Notes |
| --- | --- | --- |
| Event signatures (outer `sig`, `pqsig`) | Client, as today | Cheap (~15–70 µs native) |
| Follows | Client, once per state change | ~2–3 KB persisted per identity after dropping `rootsig` |
| DM `kem` keys and payment/zap targets | **Always the client** | A dishonest relay could swap a DM `kem` key and read messages |
| Strangers, reactions, large threads | Strict upgraded relay (or NIP-85 indexer) + random spot checks | Client verifies a random sample against a key-state from a *different* relay and flags or drops relays that serve forged attributions |
| Full / paranoid mode | Client verifies everything | Optional setting for users who don't rely on relays at all |

Because key-states are self-authenticating (`rootsig` → `pq_id`), a relay can never forge an identity change for anyone the client verified directly; at worst it can withhold a newer state (bounded by `exp`). For unfollowed strangers, relying on a relay trades bandwidth for the risk of a relay misattributing a post until a spot check catches it, which is why follows, DM keys and payments stay verified on the client.

**Caching and refresh.** Clients SHOULD:

- fetch a key-state only when an event about to be shown names an identity with a `Q` tag (or for a followed account); to learn whether a followed account has upgraded, query for key-states under its pubkey and cache a negative answer for a while;
- once `pq_id` is known, look key-states up with `{"kinds": [KIND_KEY_STATE], "#Q": [pq_id]}`, which finds every copy whichever key hosts it, even if a thief has overwritten the one under home;
- verify each state once, persist only the compact per-`pq_id` record (`C`, active/revoked keys, `kem`, taint, home copies — roughly 2–3 KB per identity, dropping the ~40 KB `rootsig`), and skip event ids already accepted;
- re-evaluate cached events only when that identity's key-state actually changes, and only for that identity;
- refetch when `ks` says a state is stale, and otherwise on a slow timer;
- verify off the UI thread: without a JIT a key-state verify takes 35–120 ms.

Trusted indexers MAY serve compact attestations of verified states (for example as NIP-85 trusted assertions) for faster cold starts, while clients verify raw states for follows, DMs and other high-value contacts.

## Encryption (Phase 1)

Senders fetch the recipient's `kem` key and run standard X-Wing encapsulation (draft-connolly-cfrg-xwing-kem-11, with no extra secp256k1 ECDH combiner), carrying the 1,120-byte ciphertext in the encrypted envelope. Sender authentication still comes from the signed seal (NIP-17 / NIP-59). This stops HNDL for NIP-17 DMs, NIP-59 gift wraps and encrypted group invitations (for example Marmot/MLS Welcomes).

The envelope itself is specified separately. It MUST pin the X-Wing draft, the KDF and AEAD, a fresh nonce per message, and AAD binding at least the recipient's KEM public key, the KEM ciphertext and the algorithm. It MUST NOT bind a sender static key in outer NIP-59 gift wraps, which would break sender privacy. Senders who don't implement the recipient's KEM algorithm can't encrypt to them.

## Phased Rollout

### Phase 1: key binding and X-Wing encryption *(no relay changes for typical accounts)*

1. Users publish a key-state under their existing npub as home, listing the npub as a Schnorr hot key, and anchor it. Clients and indexers learn `npub → pq_id` while secp256k1 is intact.
2. X-Wing encryption for DMs, gift wraps and Welcomes.
3. Signer apps take on root operations with the current root only, authorize and renew hot keys, and hand KEM keys to devices.

### Phase 2: enforcement and opt-in PQ signing *(existing relays)*

1. Devices sign with their own hot keys and `Q` tags; upgraded clients attribute and verify events, enforce `exp`, `hot_min`, revocation and sunset, and follow `ks`.
2. Accounts opt into `ml-dsa-*` with `pqsig`, starting with identity-critical events: `kind: 0`, `3`, `10002`, `10050`, KeyPackages, backup pointers and NIP-46 RPCs. (Key-states never carry `pqsig`.)
3. Legacy relays keep validating the outer `sig` unchanged; upgraded relays MAY enforce the optional policy above.

### Phase 3: native PQ events *(NIP-01 v2 / BUD-11 v2; out of scope here)*

1. Events use `pubkey = pq_id` and carry the PQ signature in the event itself, with no secp256k1 outer signature. The `rootsig` transcript already signs `pq_id` as its subject. The envelope is open (see [Open Questions](#open-questions)).
2. PQ-native accounts have no secp256k1 identity key. Because every `pq_id` is off-curve, relays and clients reject classical signatures under an off-curve `pubkey` with no lookup.
3. Relays enforce key-state rules on every write, closing relay-level overwrite DoS; Blossom servers (BUD-11 v2) verify hot-key authorization for uploads and deletes.

## Security Boundaries by Phase

| Phase | DM / gift-wrap HNDL | Identity, rotation and recovery | Impersonation if secp256k1 breaks | Relay overwrite / delete DoS | Relay changes |
| --- | --- | --- | --- | --- | --- |
| Today | Vulnerable | Vulnerable (identity burned on leak) | Vulnerable | Vulnerable | None |
| **Phase 1** | **PQ** (`x-wing`) | **PQ** (`slh-dsa-sha2-256s` + `pq_id` + OTS) | Classical, bounded by `exp` | Classical | None for typical states |
| **Phase 2** | **PQ** | **PQ** | Classical with Schnorr (bounded by `exp`); **PQ** on `ml-dsa-*` (`hot_min` or sunset) | Classical on legacy relays; blocked on upgraded relays | 1 MiB floor for relays claiming support |
| **Phase 3** | **PQ** | **PQ** | **PQ** after sunset, including first contact | **PQ** | Yes |

Legacy clients remain vulnerable indefinitely; `exp`, `hot_min`, revocations and the sunset bind only upgraded verifiers.

## Privacy Considerations

- **Device linkage.** The `Q` tag publicly groups every device's events under one identity, and relays index it, so one query lists them all. Each `key_id` links the events one PQ key signs. Sharing one hot key across apps links those apps; per-device keys trade linkage for clean revocation.
- **Rotation metadata.** `ks` and key-state updates expose when keys are added, renewed or revoked. Clients MAY omit `ks` where that matters more than freshness.
- **Public upgrade status.** Whether an account uses PQ keys, `hot_min` or classical keys is public.
- **Public by construction.** Key-states are meant to be mirrored and fetched by anyone: no device names, locations or signer endpoints belong in them.

## Limitations

- **No forward secrecy** for NIP-17 messages encrypted to a static `x-wing` key: a leaked `KEM_k` decrypts past messages sent to it. Use MLS-based protocols such as Marmot for forward secrecy and post-compromise security.
- **Home-slot squatting.** A thief holding both the home key and the current root (one signer app) can keep re-publishing current-epoch states under home, which win NIP-01 replacement on legacy relays. The owner rotates and moves home; the rotation wins for every verifier that sees it (through upgraded relays, mirrors, `ks` and client caches), not for a fresh client that reads only the squatted slot on a legacy relay.
- **Backdated revocations.** Whoever holds the current root can revoke a key with an early `revoked_at`, making the owner's own unanchored events from that key `unverified`. Revocations persist across rotations, so this can't be undone. The failure is deliberate: losing proof of authorship is safer than attributing a thief's events. Anchored events are unaffected.
- **Pre-anchored event stockpiles.** A thief who steals a hot key quietly can sign events and OpenTimestamps-anchor their hashes before the theft is noticed, then publish them after revocation. Any event anchored before `revoked_at` verifies as `valid_historical`. The only defense is setting `revoked_at` to the earliest time the key may have been compromised, accepting that unanchored legitimate posts after that point become `unverified`.
- **Physical seizure of the master seed.** Standby roots protect against losing a signer app (`Root_k`), not against losing `pq_seed` (and the standby seed, if separate). Whoever seizes the offline seed(s) controls the remaining standby chain and can rotate, revoke the owner's devices and impersonate the owner with follower continuity intact — the same failure mode as a seized `nsec`, except upgraded clients trust the continuity.
- **An npub can't be re-bound after total loss.** The earliest claim to an npub wins, so an owner who loses both the seed and the signer holding the current root can't bind the same npub to a new identity.
- **Withheld states.** A host or network attacker can withhold newer states from an isolated client. Mandatory `exp` on classical keys bounds the damage.

## Relationship to Existing Work

- **[nips#1971](https://github.com/nostr-protocol/nips/issues/1971)** (NIP-44 post-quantum security): Phase 1 addresses key derivation, discovery and hybrid encryption.
- **[PR #2434](https://github.com/nostr-protocol/nips/pull/2434)** (post-quantum identity keys): shares the sibling BIP-39 derivation and proof-of-possession reasoning, but uses ML-KEM-1024 combined with NIP-44 ECDH and ML-DSA-87. This NIP uses standard X-Wing, a hash-based root, a permanent `pq_id` with a standby chain, rotatable hot keys, expiry/sunset and OTS anchoring.
- **[PR #2575](https://github.com/nostr-protocol/nips/pull/2575)** (NIP-81, stateless PQ event signatures): the off-curve `pq_id` construction comes from it. Its `"v1:"` `sig` container is a candidate for the Phase 3 envelope, with a key-state-bound suite added for rotatable identities.
- **[PR #2586](https://github.com/nostr-protocol/nips/pull/2586)** (PQAI): minimal one-time two-way `npub` → `slh-dsa-sha2-256s` attestation with NIP-03 v2 OTS, without rotation, revocation or encryption.
- **[PR #2185](https://github.com/nostr-protocol/nips/pull/2185)** (ML-DSA-44 event signatures): overlaps Phases 2–3 and should be reconciled on signature encoding.
- **[PR #2424](https://github.com/nostr-protocol/nips/pull/2424)** (NIP-A1, key set declaration): shares the mutual-consent principle that prevents unilateral key hijacking.
- **[PR #2567](https://github.com/nostr-protocol/nips/pull/2567)** (Tabula Rasa): a clean-break binary protocol with a cutoff date, as an alternative to phased migration.
- **[NIP-03](03.md) / [PR #2569](https://github.com/nostr-protocol/nips/pull/2569)**: signature-bound v2 OTS digests used for home bindings and historical events.
- **Marmot / MLS:** PQ MLS groups can anchor their account-to-leaf authorization to the identity declared here.

## Open Questions

1. **Key-state kind.** The provisional `KIND_KEY_STATE` collides with #2434's format; reuse and extend it, or allocate a new kind?
2. **Phase 3 envelope.** Pending convergence with #2575's `"v1:" + base64url(suite_id ‖ …)` `sig` container. The `rootsig` transcript is already Phase 3-ready.
3. **Per-device signing.** Each device signing with its own key is provisional, and so are the rules built on it in [Resolving Keys to Identities](#resolving-keys-to-identities): the fifth `p` element, and latest-`created_at` merging, which loses concurrent edits from two devices.
4. **Standby chain exhaustion.** After `N` rotations the identity can't rotate again; a later version could let the last root sign a fresh chain.
5. **Root custody.** Should signers hold only a delegated key that can authorize and renew hot keys but not sign states, keeping the current root offline too?
6. **Dates and encodings.** The sunset date and default `exp`; the OpenTimestamps proof profile and how attestations for home copies are found (for example NIP-03 attestation events); NIP-19 prefixes for `pq_id` (`nid1…` / `npq1…`) and `pq_seed` (`npqsec1…`, all letters, avoiding `npub2` which renders as `npub21…`); and a NIP-49 v2 `ncryptsec` bundling `nsec` and `pq_seed`.
7. **Extensions.** Strict tags mean any key-state extension needs a new `VERSION_TAG`.
8. **KEM index.** Restoring old KEM keys means trying `kem/0 … kem/k`; the state doesn't record `k` (recording it would leak the rotation count).
