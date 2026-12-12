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

1. **Separate signing from encryption.** No standardized PQ primitive performs both signing and key exchange. Accounts need a PQ signing key (`ML-DSA` / `SLH-DSA`) and a separate PQ encryption key (`ML-KEM` / hybrid).
2. **Use a 32-byte hash commitment as the identity.** Raw PQ public keys are 1.3–2.6 KB — far too large to embed in every `pubkey`, `p` tag, and `a` tag. Hashing the initial root key to 32 bytes keeps every Nostr identifier width unchanged while maintaining 128-bit post-quantum security.
3. **Separate a Cold Root Key from per-device Hot Keys.** An offline, ultra-strong Cold Root Key authorizes lightweight, per-device Hot Signing Keys inside **one replaceable key-state event**. Daily notes stay fast and compact, stolen devices can be revoked without losing your identity, and clients can upgrade signing algorithms later without anyone changing their `npub`.

## Cryptographic Primitives

This architecture builds on finalized NIST PQC standards (FIPS 203, 204, 205) and IETF hybrid KEM constructions:

| Role | Recommended Primitive | Key / Output Size | Notes |
| --- | --- | --- | --- |
| **Cold Root Key** *(rare offline signing)* | **ML-DSA-87** *(FIPS 204, Cat 5)* or **SLH-DSA-128s** *(FIPS 205, hash-only)* | `ML-DSA-87`: 2,592 B pk / 4,627 B sig<br>`SLH-DSA-128s`: 32 B pk / 7,856 B sig | Signed only a few times per year (device add/revoke, rare root rotation). `SLH-DSA` has zero lattice assumptions. |
| **Hot Signing Keys** *(daily events, per device)* | **ML-DSA-44** *(FIPS 204, Cat 2)* | 1,312 B pk / 2,420 B sig (~3.2 KB b64) | Sub-millisecond sign & verify (as fast or faster than `secp256k1`). Seamlessly upgradable to **FN-DSA-512** (~666 B sig) once FIPS 206 finalizes. |
| **Encryption Key (KEM)** | **X-Wing** (`ML-KEM-768 + X25519`, Cat 3) or **ML-KEM-1024 + classical** (Cat 5) | `X-Wing`: 1,216 B pk / 1,120 B ct<br>`ML-KEM-1024`: 1,568 B pk / 1,568 B ct | Hybrid construction: confidentiality holds as long as *either* ML-KEM or classical ECC holds. |
| **Identity Commitment** | **SHA-256** (domain-separated) | 32 bytes (64 hex chars) | 128-bit quantum preimage / 128-bit classical collision security. Matches existing 32-byte `pubkey` / `p`-tag width. |

**Encoding rule:** PQ public keys, ciphertexts, and signatures SHOULD be **standard base64** (not hex), avoiding a 33% size penalty on the wire.

## Key Generation and Custody

All finalized NIST PQ schemes (`ML-KEM`, `ML-DSA`, `SLH-DSA`) derive their full keypairs deterministically from a **32-byte seed**. Users never back up kilobyte-sized private keys.

**CRITICAL SECURITY RULE: PQ keys MUST NOT be derived from a raw `nsec`.**
An adversary who recovers `nsec` from `npub` would run the same KDF and immediately derive the PQ private keys too, providing zero post-quantum security.

### Cold Root & Encryption Key Custody

1. **Existing accounts with a 24-word BIP-39 mnemonic (NIP-06)**:
   Because `nsec` is derived one-way (HMAC-SHA512 / BIP-32) from the mnemonic seed, recovering `nsec` does not reveal the seed. The signer derives an independent 32-byte `pq_seed` as a **sibling** from the same 256-bit mnemonic seed via HKDF (following the sibling-derivation principle of [PR #2434](https://github.com/nostr-protocol/nips/pull/2434)). No second backup is required.
2. **Existing accounts with a raw `nsec` (or 12-word mnemonic)**:
   The user **keeps their existing `nsec`** and generates **one fresh, independent 32-byte `pq_seed`** from a CSPRNG (backed up as a single 32-byte secret, e.g. `npqsec1...`, 24 words, or a v2 NIP-49 `ncryptsec` bundle holding both `nsec` and `pq_seed`). Their existing `npub1...` is linked to the new PQ identity via the dual-signed key-state event in Phase 1.
3. **Brand-new PQ-native accounts**:
   Generate one 32-byte root seed (or 24-word mnemonic) and derive the Cold Root Key, Encryption KEM Key, and (optionally, for legacy interop) `nsec` as independent one-way HKDF children.

From `pq_seed`, HKDF with distinct domain labels derives:
- the **Cold Root signing keypair**,
- an optional offline **pre-committed next Cold Root keypair** (for emergency root rotation), and
- the account's **PQ encryption keypair (KEM)**.

### Hot Device Keys

**Hot Signing Keys are NOT derived from the Cold Root seed.** Each device or client installation (phone, laptop, hardware/remote signer) generates its own fresh `ML-DSA-44` keypair locally and sends only its **public key** to the Cold Root signer to be authorized in the account's key-state event.

- The Cold Root seed never touches daily phones or web apps.
- Apps sharing one signer (e.g., Amber or a NIP-46 bunker) can share that signer's single Hot Key.

## 32-Byte Identity and Bech32 Prefix

A PQ identity is the 32-byte SHA-256 commitment to the account's initial Cold Root public key:

```text
pq_id = SHA-256("nostr-pq-id-v1" || root_alg || initial_root_pk)
```

Why **32 bytes** (and not shorter for memorability): anything human-memorable (~8–12 bytes) can be brute-forced classically with GPUs/ASICs; even 16 bytes drops to 64-bit targeted strength under Grover's algorithm. Human-friendly naming stays at the UX layer (NIP-05, petnames, QR codes), while the protocol identity stays at the 32-byte cryptographic floor.

**Distinct Bech32 prefix:** A 32-byte `pq_id` is a hash, not a `secp256k1` curve point, so it MUST NOT reuse `npub1...`. It should use a distinct all-letter NIP-19 prefix (e.g., `nid1...` or `npq1...` — avoiding a trailing digit like `npub2`, which renders awkwardly with Bech32's `1` separator as `npub21...`).

## Single Replaceable Key-State Event (No Relay Chains)

Instead of requiring relays to retain an append-only chain of key-rotation events (which breaks if any relay prunes an intermediate event), an account's entire active key state lives in **one single replaceable event** (`kind: 10xxx` TBD, e.g., extending `kind: 10203` from PR #2434):

```json
{
  "kind": 10203,
  "pubkey": "<32-byte hex: existing secp256k1 pubkey in Phases 1-2, or pq_id in Phase 3>",
  "created_at": 1796292000,
  "tags": [
    ["v", "nostr-pq/v1"],
    ["pq_id", "<32-byte hex SHA-256 commitment to initial_root_pk>"],
    ["seq", "4"],
    ["root", "ml-dsa-87", "<base64 current root_pk>"],
    ["next_root", "<32-byte hex SHA-256 commitment to offline next root_pk>"],
    ["kem", "x-wing", "<base64 encryption pk>"],
    ["hot", "<8-byte hex key_id>", "ml-dsa-44", "<base64 hot_pk_1>", "<optional exp>"],
    ["hot", "<8-byte hex key_id>", "ml-dsa-44", "<base64 hot_pk_2>", "<optional exp>"],
    ["rootsig", "ml-dsa-87", "<base64 Cold Root signature binding event fields>"]
  ],
  "content": "",
  "sig": "<64-byte hex secp256k1 signature (Phases 1-2; omitted/replaced in Phase 3)>"
}
```

### Key Properties

- **Self-contained in one fetch**: A client fetches **one** replaceable event, verifies `SHA-256(... || root_pk) == pq_id` (or walks any embedded root-rotation proof below), verifies `rootsig`, and caches the active Hot Keys and KEM key.
- **Hot-key rotation stays flat**: Adding or revoking a device simply publishes `seq + 1` signed by the Cold Root Key. Even with **30 active `ML-DSA-44` hot keys**, the entire event is only **~61–65 KB** (~3% of a 2 MiB relay). Optional `exp` timestamps allow temporary web sessions to expire automatically.
- **Monotonic `seq`**: Clients cache the highest valid `seq` seen per account and never accept a lower `seq` (blocking relay rollback attacks and `created_at` future-dating games).
- **Emergency Cold Root rotation (still one event)**: If the offline Cold Root Key itself must ever be rotated (0–2 times in a lifetime), the pre-committed `next_root` key signs the handoff and the 1-or-2-hop handoff proof (`root_0 -> root_1`) is **embedded inside this same replaceable event** (e.g., in `content` or `rot` tags). Relays still store only one event, and a stolen `root_0` cannot forge a rotation because it does not know `root_1`.

## Daily Events

Once an account's key-state event is cached, **daily events never carry a 1.3 KB public key**:

- `pubkey` remains the user's permanent **32-byte identity** (unchanged across devices and rotations).
- The PQ signature carries only the 8-byte `key_id` (telling verifiers which active Hot Key to check) plus the `ML-DSA-44` signature (~3.2 KB base64).

```json
["pqsig", "<8-byte hex key_id>", "ml-dsa-44", "<base64 signature over event id>"]
```

If a phone is stolen or a web client leaks its Hot Key, the user publishes `seq + 1` from their Cold Root Key removing that `key_id`. Their identity, followers, history, and group memberships stay intact.

## Phased Rollout

### Phase 1: Key Binding and Hybrid PQ Encryption *(Zero Relay Changes)*

Works on **unmodified NIP-01 relays** today:

1. **Publish the dual-signed key-state event** under the user's existing `npub1...` (counter-signed by `rootsig` as proof of possession). Clients and Web-of-Trust indexers pin `npub1 -> (pq_id, root_pk, seq)` while `secp256k1` is still intact.
2. **Hybrid PQ Encryption (NIP-44 v3 / hybrid seal envelope)**: Senders fetch the recipient's published `kem` public key, combine `ML-KEM` / `X-Wing` encapsulation with classical NIP-44 ECDH via HKDF (binding ciphertext and public keys in the combiner/AAD), and prepend the KEM ciphertext inside `content`. Immediately stops HNDL for NIP-17 DMs, NIP-59 gift wraps, and encrypted group invitations (e.g., Marmot/MLS Welcomes).
3. **Signer updates (NIP-46, NIP-55, NIP-07, NIP-49)**: Signers store the 32-byte `pq_seed` and device Hot Key beside `nsec`, adding PQ signing and hybrid decrypt/encrypt methods.

### Phase 2: Dual-Signed Events *(Soft Transition on Existing Relays)*

1. Upgraded clients attach the `pqsig` tag (signed by the device's Hot Key) to outgoing events — prioritizing identity-critical replaceable events first (`kind: 0`, `3`, `10002`, `10050`, `10203`, KeyPackages, backup pointers, NIP-46 RPCs), then regular notes.
2. **Legacy relays** continue validating the classical `sig` unchanged.
3. **Upgraded clients** verify `pqsig` against the pinned key-state event and reject classical-only forgeries or unauthenticated key-state overwrites once an account has anchored a PQ identity.

### Phase 3: Native PQ Relays and Media Servers *(NIP-01 v2 / BUD-11 v2)*

1. **Relays** cache each active writer's single replaceable key-state event (writers push it on first connect if absent), enforce `new_seq > stored_seq` and `rootsig` on key-state updates, and validate Hot-Key signatures directly — closing relay-level overwrite DoS if `secp256k1` breaks.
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
- **[PR #2434](https://github.com/nostr-protocol/nips/pull/2434)** (*Post-Quantum Identity Keys, `kind: 10203`*): Shares the same sibling BIP-39 derivation rule, proof-of-possession reasoning, and hybrid DM envelope. This architecture builds directly on that Phase 1 foundation by adding a 32-byte `pq_id`, two-tier rotatable Hot Keys (solving the `ML-DSA-87` per-note size bottleneck), monotonic `seq` + `rootsig` rotation, and a concrete Phase 2/3 path.
- **[PR #2424](https://github.com/nostr-protocol/nips/pull/2424)** (*NIP-A1: Key Set Declaration*): Shares the mutual-attestation principle preventing unilateral key hijacking.
- **Marmot / MLS group messaging**: Protocols running PQ MLS (`ML-KEM` + `ML-DSA`) can anchor their account-to-leaf authorization proofs directly to the PQ identity declared here, rather than remaining dependent on classical `secp256k1` proofs.

## Open Questions

1. **Cold Root algorithm**: Standardize on `ML-DSA-87` (Cat 5 / CNSA 2.0, 4.6 KB sig), `SLH-DSA-128s` (pure hash-based, 32 B pk, 7.8 KB sig, zero lattice risk), or allow either via the `root` algorithm tag?
2. **KEM tier**: `X-Wing` (`ML-KEM-768 + X25519`, IETF/TLS/MLS default) vs. `ML-KEM-1024 + classical` (CNSA 2.0 / Australia ISM post-2030, as in PR #2434)?
3. **NIP-19 prefixes & NIP-49 v2**: Which all-letter Bech32 prefixes (`nid1...` / `npq1...` for 32-byte `pq_id`; `npqsec1...` for independent 32-byte `pq_seed`), and how should NIP-49 `ncryptsec` v2 bundle `nsec + pq_seed` for raw-key users?
4. **Key-state kind**: Reuse and extend `kind: 10203` from PR #2434 (keeping Phase 1 unified), or allocate a separate kind?
5. **Pre-rotation (`next_root`)**: Should KERI-style Cold Root pre-rotation be optional (simpler UX, hot-key rotation still works) or required from `seq: 0`?
