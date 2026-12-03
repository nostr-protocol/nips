NIP-XX
======

Post-Quantum Rotatable Identities and Hybrid Encryption
-------------------------------------------------------

`draft` `optional`

This NIP describes a high-level, phased architecture for upgrading Nostr to post-quantum cryptography (PQC) while simultaneously solving Nostr's long-standing **key rotation and per-device compromise recovery** problem — using a **single replaceable key-state event** (no relay event chains) and requiring **no relay flag day**.

It is intentionally an architectural overview ("the map") so client, signer, and relay developers can align on the overall stack before finalizing wire-level byte layouts, exact kind numbers, and test vectors in focused companion NIPs.

## Motivation

Today, Nostr uses a single `secp256k1` keypair for three jobs:

1. **Identity**: the 32-byte public key (`npub1...`) *is* the user's identifier.
2. **Authentication**: BIP-340 Schnorr signatures on every NIP-01 event.
3. **Encryption**: static/ephemeral ECDH inside NIP-44 and NIP-59 gift wraps.

This coupling creates two problems at once:

- **Post-quantum exposure**: Shor's algorithm (and accelerating AI/mathematical cryptanalysis) threatens `secp256k1`. Encrypted traffic recorded today faces **Harvest-Now, Decrypt-Later (HNDL)** disclosure; once `secp256k1` can be broken live, attackers can impersonate any user and overwrite replaceable records (`kind: 0`, `3`, `10002`, `10050`).
- **No key rotation**: Because the master `nsec` sits hot in mobile apps, web clients, and extensions, a single leaked key permanently burns the user's identity and social graph.

Moving to PQC forces two cryptographic changes — and embracing a third turns the migration into a major UX upgrade for every Nostr user:

1. **Separate signing from encryption.** No standardized PQ primitive performs both signing and key exchange. Accounts need PQ signing keys and a separate PQ encryption key (KEM).
2. **Separate a Cold Root Key from per-device Hot Keys.** An offline, hash-based Cold Root Key (`SLH-DSA`) authorizes lightweight, per-device Hot Signing Keys (`ML-DSA-44`) inside **one replaceable key-state event**. Daily notes stay fast and compact, stolen devices can be revoked without losing your identity, and clients can rotate signing or encryption algorithms later without anyone ever changing their identity.
3. **Use a permanent 32-byte genesis hash as the identity.** Hashing the initial root key + pre-committed escape-hatch root to 32 bytes keeps every Nostr `pubkey`, `p` tag, and `a` tag at 32 bytes (quantum-safe collision/preimage floor), supports `SLH-DSA-256s` and emergency root rotation without changing your identity, and avoids fragile multi-event chains on relays.

## Cryptographic Primitives

The three roles have very different risk profiles and use the right primitive for each:

| Role | Recommended Primitive | Key / Output Size | Why This Fits |
| --- | --- | --- | --- |
| **Cold Root Key** *(permanent offline anchor, rare use)* | **SLH-DSA-SHA2-256s** *(FIPS 205, Cat 5, pure hash-based)* | `256s`: **64 B pk** / 29,792 B sig (~39.7 KB b64)<br>*(lighter tiers: `128s` 32 B / 7,856 B; `192s` 48 B / 16,224 B)* | **Pure hash-based** (zero lattice or ECC assumptions) at maximum Category 5 security. Used only a few times a year, so ~0.5–1.2 s native sign (~1.5–2 ms verify) and ~40 KB signature don't hurt. *(Optional alternative: `ML-DSA-87`.)* |
| **Hot Signing Keys** *(daily events, per device, rotatable)* | **ML-DSA-44** *(FIPS 204, Cat 2, pure PQ)* | 1,312 B pk / 2,420 B sig (~3.2 KB b64) | Sub-millisecond sign & verify (faster to verify than `secp256k1` in native implementations). No ECC hybrid needed here; if lattices ever weaken, the `SLH-DSA` Cold Root rotates to a replacement scheme (or future `FN-DSA-512`, ~666 B sig). |
| **Encryption Key (KEM)** *(DMs / Welcomes, HNDL-sensitive)* | **Hybrid KEM**: **X-Wing** (`ML-KEM-768 + X25519`) today; **ML-KEM + HQC** (or pure **HQC**) once FIPS finalizes | `X-Wing`: 1,216 B pk / 1,120 B ct<br>`HQC-128`: 2,249 B pk / 4,433 B ct | Past ciphertexts live forever, so hedging across math families matters. `HQC` (code-based, NIST-selected Mar 2025) provides true non-lattice diversity once standardized. |
| **Identity Commitment** | **SHA-256** (domain-separated) | 32 bytes (64 hex chars) | 128-bit quantum preimage / 128-bit classical collision resistance; preserves Nostr's 32-byte identifier width. |

**Encoding rule:** PQ public keys, ciphertexts, and signatures SHOULD be **standard base64** (`1.33×` raw bytes) rather than hex (`2.0×` raw bytes — base64 saves 33% over hex inside JSON events).

## Key Generation and Custody

All finalized NIST PQ schemes (`ML-KEM`, `ML-DSA`, `SLH-DSA`) derive their full keypairs deterministically from a compact seed. A single **32-byte (256-bit) master seed** — such as a 24-word BIP-39 mnemonic — already matches **NIST Category 5** (256-bit classical / 128-bit quantum Grover security), matching `SLH-DSA-256s`, `ML-DSA-87`, and `ML-KEM-1024` without requiring longer seed phrases. Users never back up kilobyte-sized private keys.

**CRITICAL SECURITY RULE: PQ keys MUST NOT be derived from a raw `nsec`.**
An adversary who recovers `nsec` from `npub` would run the same KDF and immediately derive the PQ private keys too, providing zero post-quantum security.

### Master Seed & Flat HKDF Derivation

1. **Existing accounts with a 24-word BIP-39 mnemonic (NIP-06)**:
   Because `nsec` is derived one-way (HMAC-SHA512 / BIP-32) from the mnemonic seed, recovering `nsec` does not reveal the seed. The signer derives an independent 32-byte `pq_seed` as a **sibling** from the same 256-bit mnemonic seed via HKDF (following the sibling-derivation principle of [PR #2434](https://github.com/nostr-protocol/nips/pull/2434)).
2. **Existing accounts with a raw `nsec` (or 12-word mnemonic)**:
   A 12-word mnemonic has only 128 bits of entropy (~64-bit Grover), so the user **keeps their existing `nsec`** and generates **one fresh, independent 32-byte `pq_seed`** from a CSPRNG (backed up as a single 32-byte secret, e.g. `npqsec1...`, 24 words, or a v2 NIP-49 `ncryptsec` bundle holding both `nsec` and `pq_seed`). Their existing `npub1...` is linked to the new PQ identity via the dual-signed key-state event in Phase 1.
3. **Brand-new PQ-native accounts**:
   Generate one 32-byte master seed (or 24-word mnemonic) and derive all account-level keys — and optionally a legacy `nsec` — as independent one-way HKDF siblings.

Rather than a complex BIP-32-style derivation tree, account-level keys across any cipher suite use **one flat PQ-safe HKDF convention** that stretches `pq_seed` to whatever seed length each primitive requires (`SLH-DSA-256s`: 96 B, `X-Wing`: 32 B, `ML-KEM`: 64 B, etc.):

```text
derive(pq_seed, purpose, index, alg, out_len) =
  HKDF-SHA512(ikm = pq_seed, salt = "nostr-pq-v1", info = "{purpose}/{index}/{alg}", len = out_len)
```

Only two purposes live under `pq_seed`:

- **`root/{index}/{alg}`** (`index = 0, 1, ...`): derives `Root_0` (e.g., `SLH-DSA-SHA2-256s`, 96 B) and, for single-backup UX, standby `Root_1` (`index = 1`). Almost never increments beyond `0` or `1` in a lifetime.
  - **Custody tradeoff for `Root_1`:** Deriving `Root_1` from the same `pq_seed` gives single-backup UX, root algorithm agility, and recovery if an exported `Root_0` leaks while `pq_seed` stays cold. For recovery even from **complete `pq_seed` theft**, high-security users generate `Root_1` from a **separate** offline backup. Both produce the exact same wire format.
- **`kem/{index}/{alg}`** (`index = 0, 1, ...`): derives the account's encryption keypairs (`KEM_0`, `KEM_1`, ...), incrementing only on KEM compromise or algorithm upgrade (e.g., `X-Wing` → `ML-KEM + HQC`).
  - **KEM custody:** Because daily devices must decrypt incoming DMs, the cold signer hands **only the derived `KEM_k` private key** (never `pq_seed`) to devices. Because HKDF is one-way, a stolen device cannot derive `pq_seed`, `Root_0`, or `KEM_{k+1}` — and restoring your 24-word backup re-derives `KEM_0..k` to decrypt historical DMs.

### Hot Device Keys

**Hot Signing Keys are NOT derived from `pq_seed`.** Two ergonomic workflows are supported with the exact same wire format:

1. **Device / signer generated**: Each phone, laptop, or shared signer (e.g., Amber, NIP-07 extension, NIP-46 bunker) generates its own fresh `ML-DSA-44` keypair locally and sends only its **public key** to the Cold Root signer to be authorized in the key-state event. Trying new apps through a shared signer requires **zero** Cold Root touches.
2. **Pre-authorized hot seeds**: Because an `ML-DSA-44` private key is just a 32-byte seed, users can also pre-authorize one or two disposable Hot Keys ahead of time (optionally with a short `exp`) and keep their 32-byte seeds in a password manager for pasting into standalone apps. It feels like pasting an `nsec` today, except a leak only burns that single Hot Key.

In both cases, `pq_seed` never touches daily phones or web apps.

## Permanent 32-Byte Identity and Pre-Committed Root Rotation

Your permanent 32-byte identity (`pq_id`) is a genesis hash committing to **both** your initial Cold Root public key (`Root_0_pk`) **and** a hidden standby escape-hatch root key (`next_0 = SHA-256("nostr-next-root" || alg_1 || Root_1_pk)`):

```text
pq_id = SHA-256("nostr-pq-id-v1" || alg_0 || Root_0_pk || next_0)
```

*(Exact canonical length-prefixing/delimiting — and any empty/zero placeholder if `next_0` is made optional — will be pinned in the companion wire specification.)*

- **Why 32 bytes (and not shorter)?** Anything human-memorable (~8–12 bytes) can be brute-forced today with GPUs/ASICs, and even 16 bytes drops to 64-bit targeted strength under Grover's algorithm. Human naming stays at the UX layer (NIP-05, petnames, QR codes).
- **Distinct Bech32 prefix:** A 32-byte `pq_id` is a hash, not a `secp256k1` curve point, so it MUST NOT reuse `npub1...`. Use a distinct all-letter NIP-19 prefix (e.g., `nid1...` or `npq1...`, avoiding a trailing digit like `npub2` which renders with Bech32's `1` separator as `npub21...`).
- **Your `pq_id` NEVER changes on rotation:** Even if you rotate `Root_0 -> Root_1` (or `Root_1 -> Root_2`), you keep the **exact same 32-byte `pq_id`**, followers, `p` tags, and historical events.

### How Emergency Cold Root Rotation Works (Still One Event)

If `Root_0` is ever compromised or its algorithm is deprecated:

1. You pull your standby **`Root_1`** out of cold storage, generate a fresh standby `Root_2` (`next_1`, which may use any new algorithm available at that time), and publish an updated replaceable key-state event under your **original `pq_id`** with `root_epoch` incremented (`0 -> 1`).
2. The single replaceable event embeds the 1-step rotation receipt (`alg_0`, `Root_0_pk`, `alg_1`, `Root_1_pk`, `next_1`, signed by `Root_1` — `Root_0` does not need to sign). Any subsequent rotation (`Root_1 -> Root_2`) embeds each prior root's signed `next_k` commitment in the same replaceable event.
3. Any stranger fetches that **one** replaceable event, recomputes `next_0 = SHA-256("nostr-next-root" || alg_1 || Root_1_pk)`, checks `SHA-256("nostr-pq-id-v1" || alg_0 || Root_0_pk || next_0) == pq_id`, and verifies `Root_1`'s signatures (and any chained `next_k` steps).
4. **`root_epoch` strictly overrides `seq`**: even if a thief with `Root_0` spams `root_epoch: 0, seq: 9999999`, a valid `root_epoch: 1` event signed by `Root_1` permanently supersedes and kills `Root_0` everywhere. And because `Root_1_pk` was never exposed publicly before rotation (only its SHA-256 hash), `Root_1` has zero public-key exposure while in standby.

## Single Replaceable Key-State Event (No Relay Chains)

An account's entire key state — active Hot Keys, cleanly retired Hot Keys (for historical verification), Encryption KEM key, and any rare root-rotation receipts — lives in **one single replaceable event** (`kind: 10xxx` TBD, e.g., extending `kind: 10203` from PR #2434):

```json
{
  "kind": 10203,
  "pubkey": "<32-byte hex: existing secp256k1 pubkey in Phases 1-2, or pq_id in Phase 3>",
  "created_at": 1796292000,
  "tags": [
    ["v", "nostr-pq/v1"],
    ["pq_id", "<32-byte hex genesis commitment>"],
    ["root_epoch", "0"],
    ["seq", "4"],
    ["root", "slh-dsa-sha2-256s", "<base64 current root_pk>"],
    ["next_root", "<32-byte hex SHA-256 commitment to offline next root_pk>"],
    ["kem", "x-wing", "<base64 encryption pk>"],
    ["hot", "<8-byte hex key_id>", "ml-dsa-44", "<base64 hot_pk_1>", "active", "<optional exp>"],
    ["hot", "<8-byte hex key_id>", "ml-dsa-44", "<base64 hot_pk_2>", "retired", "<retired_at>"],
    ["rootsig", "slh-dsa-sha2-256s", "<base64 Cold Root signature binding event fields>"]
  ],
  "content": "",
  "sig": "<64-byte hex secp256k1 signature (Phases 1-2; omitted/replaced in Phase 3)>"
}
```

### Active, Retired, and Revoked Hot Keys (Historical Verification)

- **`active`**: Currently authorized to sign new events (optionally bounded by an `exp` timestamp so temporary web logins expire automatically).
- **`retired`** *(with `retired_at`)*: Cleanly retired old devices stay in the replaceable event so new clients scrolling back years into history can still verify old notes from one fetch, while rejecting any new events claiming timestamps after `retired_at`. Because Nostr `created_at` is self-asserted, `retired` assumes the old device's private key was securely wiped; if compromise is ever suspected later, move the key to `revoked` or drop it.
- **Compromised / revoked keys**: Dropped from the event (or explicitly marked `revoked`) so clients stop trusting them.
- **Size math**: An `SLH-DSA-SHA2-256s` base event (root + `rootsig` + `X-Wing` KEM) is ~42 KB, and each `ML-DSA-44` Hot Key adds ~1.8 KB base64. That puts **3 devices ≈ 48 KB**, **30 devices ≈ 96 KB**, and **50 lifetime active + retired devices ≈ 132 KB** (~6.5% of a 2 MiB+ PQ-ready relay event limit).

## Daily Events

Once an account's key-state event is cached, **daily events never carry a 1.3 KB public key**:

- `pubkey` remains the user's permanent **32-byte identity** (unchanged across devices and rotations).
- The PQ signature carries only the 8-byte `key_id` (telling verifiers which Hot Key in the key-state event to check) plus the `ML-DSA-44` signature (~3.2 KB base64):

```json
["pqsig", "<8-byte hex key_id>", "ml-dsa-44", "<base64 signature over event id>"]
```

If a phone is stolen or a web client leaks its Hot Key, the Cold Root publishes `seq + 1` revoking that `key_id`. Your identity, followers, and history remain intact.

## Phased Rollout

### Phase 1: Key Binding and Hybrid PQ Encryption *(Zero Relay Changes)*

Works on **unmodified NIP-01 relays** today (assuming sufficient relay max-event size for key-state events, targeting ≥ 2 MiB limits across the network):

1. **Publish the dual-signed key-state event** under the user's existing `npub1...` (counter-signed by `rootsig` as proof of possession). Clients and Web-of-Trust indexers pin `npub1 -> (pq_id, root_pk, root_epoch, seq)` while `secp256k1` is still intact.
2. **Hybrid PQ Encryption (NIP-44 v3 / hybrid seal envelope)**: Senders fetch the recipient's published `kem` public key, combine hybrid KEM encapsulation with classical NIP-44 ECDH via HKDF (binding ciphertext and public keys in the combiner/AAD), and prepend the KEM ciphertext inside `content`. Immediately stops HNDL for NIP-17 DMs, NIP-59 gift wraps, and encrypted group invitations (e.g., Marmot/MLS Welcomes).
3. **Signer updates (NIP-46, NIP-55, NIP-07, NIP-49)**: Signers store the derived `KEM` key and device Hot Key beside `nsec` (keeping `pq_seed` offline or in a cold signer), adding PQ signing and hybrid encrypt/decrypt RPCs.

### Phase 2: Dual-Signed Events *(Soft Transition on Existing Relays)*

1. Upgraded clients attach the `pqsig` tag (signed by the device's Hot Key) to outgoing events — prioritizing identity-critical replaceable events first (`kind: 0`, `3`, `10002`, `10050`, `10203`, KeyPackages, backup pointers, NIP-46 RPCs), then regular notes.
2. **Legacy relays** continue validating the classical `sig` unchanged.
3. **Upgraded clients** verify `pqsig` against the pinned key-state event (`(root_epoch, seq)` monotonic) and reject classical-only forgeries or unauthenticated key-state overwrites once an account has anchored a PQ identity.

### Phase 3: Native PQ Relays and Media Servers *(NIP-01 v2 / BUD-11 v2)*

1. **Relays** cache each active writer's single replaceable key-state event (writers push it on first connect if absent), enforce monotonic `(root_epoch, seq)` and `rootsig` on key-state updates, and validate Hot-Key signatures directly — closing relay-level overwrite DoS if `secp256k1` breaks.
2. **PQ-native accounts** (`nid1...` / `npq1...`) operate with no `secp256k1` key at all.
3. **Blossom servers (BUD-11 v2)** verify PQ authorization tokens for uploads and deletes.

## Security Boundaries by Phase

| Phase | DM / Gift-Wrap HNDL | Client Impersonation (if `secp256k1` breaks) | Stolen Device / Hot-Key Recovery | Relay Overwrite / Delete DoS | Relay Changes Needed |
| --- | --- | --- | --- | --- | --- |
| Today | Vulnerable | Vulnerable | None (identity burned) | Vulnerable | None |
| **Phase 1** | **Protected** | Classical (PQ roots anchored & pinned) | Available via Cold Root | Classical | **None** |
| **Phase 2** | **Protected** | **Protected** (for pinned accounts) | **Protected** | Classical | **None** |
| **Phase 3** | **Protected** | **Protected** (including cold first contact) | **Protected** | **Protected** | **Yes** |

## Relationship to Existing Work

- **[nips#1971](https://github.com/nostr-protocol/nips/issues/1971)** (*NIP-44: post-quantum security*): Phase 1 addresses key derivation, key discovery, and hybrid encryption directly.
- **[PR #2434](https://github.com/nostr-protocol/nips/pull/2434)** (*Post-Quantum Identity Keys, `kind: 10203`*): Shares the sibling BIP-39 derivation rule, proof-of-possession reasoning, and hybrid DM envelope. This architecture builds on that Phase 1 foundation by adding a hash-based `SLH-DSA-SHA2-256s` Cold Root, a permanent 32-byte `pq_id` with pre-committed root rotation, rotatable `ML-DSA-44` Hot Keys (avoiding 6.2 KB `ML-DSA-87` signatures on every daily note), and a concrete Phase 2/3 path.
- **[PR #2185](https://github.com/nostr-protocol/nips/pull/2185)** (*Add NIP for PQ*): Focuses on `ML-DSA-44` event signatures without key binding or encryption; overlaps Phases 2–3 and should be reconciled on signature encoding.
- **[PR #2424](https://github.com/nostr-protocol/nips/pull/2424)** (*NIP-A1: Key Set Declaration*): Shares the mutual-attestation principle preventing unilateral key hijacking.
- **[PR #2567](https://github.com/nostr-protocol/nips/pull/2567)** (*NIP-PQ: Tabula Rasa*): Explores a clean-break binary protocol with a fixed cutoff date as an alternative to phased JSON migration.
- **Marmot / MLS group messaging**: Protocols running PQ MLS (`ML-KEM` + `ML-DSA`) can anchor their account-to-leaf authorization proofs (`account-identity-proof-v3`) directly to the PQ identity declared here, rather than remaining dependent on classical `secp256k1` proofs.

## Open Questions

1. **Cold Root tier**: Default to `SLH-DSA-SHA2-256s` (Cat 5, 64 B pk, 29.8 KB sig) vs. smaller `SLH-DSA-SHA2-128s` / `192s`, or allow any standardized `SLH-DSA` tier via the `root` algorithm tag?
2. **KEM tier & non-lattice hedge**: Start with `X-Wing` (`ML-KEM-768 + X25519`) and add `ML-KEM + HQC` / pure `HQC` once NIST finalizes HQC (expected ~2027), or also consider `ML-KEM-1024 + classical` (as in PR #2434)?
3. **NIP-19 prefixes & NIP-49 v2**: Which all-letter Bech32 prefixes (`nid1...` / `npq1...` for 32-byte `pq_id`; `npqsec1...` for independent 32-byte `pq_seed`), and how should NIP-49 `ncryptsec` v2 bundle `nsec + pq_seed` for raw-key users?
4. **Key-state kind**: Reuse and extend `kind: 10203` from PR #2434 (keeping Phase 1 unified), or allocate a separate kind?
5. **Pre-rotation (`next_root`)**: Require `next_root` at `pq_id` genesis (maximum recovery protection) or allow omitting it for simpler single-seed users (still getting full Hot-Key rotation)?
