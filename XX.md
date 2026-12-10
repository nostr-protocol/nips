NIP-XX
======

Post-Quantum Rotatable Identities and Hybrid Encryption
-------------------------------------------------------

`draft` `optional`

This NIP describes a high-level, phased architecture for upgrading Nostr to post-quantum cryptography (PQC) while solving Nostr's long-standing **key rotation and per-device compromise recovery** problem — using a **single replaceable key-state event** (no relay event chains) and requiring **no relay flag day**.

It is intentionally an architectural overview ("the map") so client, signer, and relay developers can align on the overall stack before finalizing wire-level byte layouts, exact kind numbers, and test vectors in focused companion NIPs.

## Motivation

Today, Nostr uses a single `secp256k1` keypair for three jobs:

1. **Identity**: the 32-byte public key (`npub1...`) *is* the user's identifier.
2. **Authentication**: BIP-340 Schnorr signatures on every NIP-01 event.
3. **Encryption**: static/ephemeral ECDH inside NIP-44 and NIP-59 gift wraps.

This coupling leaves Nostr with two structural gaps:

- **No key rotation**: Because the master `nsec` sits hot in mobile apps, web clients, and extensions, a single leaked key permanently burns the user's identity and social graph.
- **Post-quantum and cryptanalytic exposure**: Shor's algorithm — as well as new classical math or AI-discovered attacks on any single primitive — threatens `secp256k1`. Encrypted traffic recorded today faces **Harvest-Now, Decrypt-Later (HNDL)** disclosure; once `secp256k1` can be broken live, attackers can impersonate any user and overwrite replaceable records (`kind: 0`, `3`, `10002`, `10050`).

### Design Goals

1. **Key rotation and per-device compromise recovery** — the primary goal; Nostr has never had it.
2. **Post-quantum readiness**, with protection *now* where it matters most (HNDL on encrypted DMs).
3. **Algorithm agility** — protect against both a future quantum computer *and* new classical math or AI-discovered attacks on any single primitive.
4. **Minimal burden on the network and constrained devices** (ESP32 and similar) — keep defaults to as few algorithms as possible, adding new ones over time by amendment.

Three architectural shifts achieve all four goals together:

1. **Separate signing from encryption.** No standardized PQ primitive performs both signing and key exchange. Accounts need signing keys and a separate PQ **Encryption Key** (KEM).
2. **Separate a Cold Root Key from rotatable Hot Signing Keys.** An offline, hash-based Cold Root Key (`slh-dsa-sha2-256s`) authorizes per-device **Hot Signing Keys** inside **one replaceable key-state event**. Hot Signing Keys default to `schnorr-secp256k1` today — zero new daily-signing primitives on the network — with `ml-dsa-44` supported immediately for users and clients opting into PQ daily signatures. Stolen devices can be revoked without losing your identity, and algorithms can rotate without anyone ever changing their identity.
3. **Use a permanent 32-byte genesis hash as the identity.** Hashing the initial root key + pre-committed escape-hatch root to 32 bytes keeps every Nostr `pubkey`, `p` tag, and `a` tag at 32 bytes, supports `slh-dsa-sha2-256s` and emergency root rotation without changing your identity, and avoids fragile multi-event chains on relays.

## Algorithm Registry

Security levels differ by tier on purpose: long-lived, non-rotatable anchors get maximum post-quantum security, while rotatable, burnable keys get lighter primitives. New algorithms are added by amendment through the existing `alg` fields rather than front-loading options.

| Role | Default | Additional / Reserved |
| --- | --- | --- |
| `pq_id` | SHA-256 (fixed) | — |
| Cold Root Key | `slh-dsa-sha2-256s` | — |
| Hot Signing Key | `schnorr-secp256k1` | `ml-dsa-44` *(supported now for opt-in PQ signing; mandatory after sunset)*; optional higher tiers (`ml-dsa-65` / `ml-dsa-87`) |
| Encryption Key (KEM) | `x-wing` | Optional Category 5 `ML-KEM-1024` hybrid; HQC hybrid *(reserved once HQC is FIPS-standardized)* |

**Parameter-level flexibility:** Because every Hot Signing Key and Encryption Key carries an explicit `alg` tag, users or organizations with stricter compliance bars (such as CNSA 2.0 or ASD ISM) can opt into higher parameter levels within the same standardized families — e.g., `ml-dsa-65`/`ml-dsa-87` for Hot Signing Keys or a Category 5 `ML-KEM-1024` hybrid for Encryption Keys (where recorded ciphertexts cannot be upgraded retroactively). Supporting optional parameter tiers adds some surface area, but far less fragmentation than incompatible protocols because every library implementing FIPS 203 (`ML-KEM`) and FIPS 204 (`ML-DSA`) already ships all parameter levels together.

### Primitive Sizes and Rationale

| Role | Primitive | Key / Output Size | Why This Fits |
| --- | --- | --- | --- |
| **Identity Commitment (`pq_id`)** | **SHA-256** (domain-separated) | 32 B (64 hex chars) | Preserves Nostr's 32-byte identifier width with ~$2^{128}$ second-preimage resistance under Grover. |
| **Cold Root Key** *(rare offline anchor)* | **SLH-DSA-SHA2-256s** *(FIPS 205, Cat 5)* | 64 B pk / 29,792 B sig (~39.7 KB b64) | Pure hash-based (zero lattice or ECC assumptions) at maximum Category 5 security. Used only a few times a year, so ~0.5–1.2 s native sign (~1.5–2 ms verify) and ~40 KB signature are negligible. |
| **Hot Signing Key** *(daily events, per device, rotatable)* | **schnorr-secp256k1** *(BIP-340, default)*<br>**ml-dsa-44** *(FIPS 204, opt-in PQ / successor)* | `schnorr`: 32 B pk / 64 B sig<br>`ml-dsa-44`: 1,312 B pk / 2,420 B sig (~3.2 KB b64) | `schnorr-secp256k1` adds zero new primitives or overhead today and fits constrained devices; hot signing keys are rotatable and burnable by design. `ml-dsa-44` is compact enough for daily PQ signing (sub-millisecond sign & verify, faster to verify than `secp256k1` natively) and can be adopted immediately. |
| **Encryption Key (KEM)** *(DMs / Welcomes, HNDL-sensitive)* | **X-Wing** *(IETF CFRG draft: `ML-KEM-768 + X25519` + SHA3-256 combiner)* | 1,216 B pk / 1,120 B ct / 32 B shared secret | Hash-based schemes cannot provide encryption or key exchange (only signatures), so a PQ KEM must rest on lattices or codes. Using standard X-Wing with no custom combiner ensures a lattice break falls back to today's classical security, never worse. Sender authentication stays in the signed NIP-17 / NIP-59 seal. |

**Implementation tiers:**

- **Verify-only devices** (constrained hardware such as ESP32, or verification-only relays): need only **SHA-2 + `secp256k1`**. Because `SLH-DSA-SHA2` verification is pure SHA-2 hashing, no new cryptographic library is required.
- **PQ-signing-capable clients and relays**: additionally support **`ML-DSA-44`** (FIPS 204) for accounts using PQ Hot Signing Keys.
- **Encryption-capable clients**: additionally need **`ML-KEM-768`**, **`X25519`**, and **`SHA-3`/`SHAKE`** (for standard X-Wing).

**Encoding rule:** All cryptographic keys, ciphertexts, and signatures inside this NIP's new tags (`root`, `kem`, `hot`, `rootsig`, `pqsig`) SHOULD use **standard base64** (`1.33×` raw bytes — saving 33% over hex) uniformly across algorithms, including `schnorr-secp256k1`, so parsers use one decode rule per slot. Existing NIP-01 top-level fields (`pubkey`, `sig`) and short hash/identifier fields (`pq_id`, `next_root`, `key_id`) stay **lowercase hex** for relay filter and index compatibility.

## Key Generation, Custody, and Signer Apps

All finalized NIST PQ schemes (`ML-KEM`, `ML-DSA`, `SLH-DSA`) derive their full keypairs deterministically from a compact seed. A single **32-byte (256-bit) master seed** — such as a 24-word BIP-39 mnemonic — already matches **NIST Category 5** (256-bit classical / 128-bit quantum Grover security), matching `slh-dsa-sha2-256s` without requiring longer seed phrases. Users never back up kilobyte-sized private keys.

**CRITICAL SECURITY RULE: PQ keys MUST NOT be derived from a raw `nsec`.**
An adversary who recovers `nsec` from `npub` would run the same KDF and immediately derive the PQ private keys too, providing zero post-quantum security.

### Master Seed & Flat HKDF Derivation

1. **Existing accounts with a 24-word BIP-39 mnemonic (NIP-06)**:
   Because `nsec` is derived one-way (HMAC-SHA512 / BIP-32) from the mnemonic seed, recovering `nsec` does not reveal the seed. The signer derives an independent 32-byte `pq_seed` as a **sibling** from the same 512-bit BIP-39 seed (256-bit entropy) via HKDF (following the sibling-derivation principle of [PR #2434](https://github.com/nostr-protocol/nips/pull/2434)).
2. **Existing accounts with a raw `nsec` (or 12-word mnemonic)**:
   A 12-word mnemonic has only 128 bits of entropy (~64-bit Grover), so the user **keeps their existing `nsec`** and generates **one fresh, independent 32-byte `pq_seed`** from a CSPRNG (backed up as a single 32-byte secret, e.g. `npqsec1...`, 24 words, or a v2 NIP-49 `ncryptsec` bundle holding both `nsec` and `pq_seed`). Their existing `npub1...` is linked to the new PQ identity via the dual-signed key-state event in Phase 1.
3. **Brand-new PQ-native accounts**:
   Generate one 32-byte master seed (or 24-word mnemonic) and derive all account-level keys — and optionally a legacy `nsec` — as independent one-way HKDF siblings.

Rather than a complex BIP-32-style derivation tree, account-level keys across any cipher suite use **one flat PQ-safe HKDF convention** that stretches `pq_seed` to whatever seed length each primitive requires (`slh-dsa-sha2-256s`: 96 B, `x-wing`: 32 B, etc.):

```text
derive(pq_seed, purpose, index, alg, out_len) =
  HKDF-SHA512(ikm = pq_seed, salt = "nostr-pq-v1", info = "{purpose}/{index}/{alg}", len = out_len)
```

*(The fixed `"nostr-pq-v1"` salt deliberately domain-separates this derivation from [PR #2434](https://github.com/nostr-protocol/nips/pull/2434) so the same mnemonic cannot collide across both schemes.)*

Only two purposes live under `pq_seed`:

- **`root/{index}/{alg}`** (`index = 0, 1, ...`): derives `Root_0` (`slh-dsa-sha2-256s`, 96 B) and, for single-backup UX, standby `Root_1` (`index = 1`). Almost never increments beyond `0` or `1` in a lifetime.
  - **Custody tradeoff for `Root_1`:** Deriving `Root_1` from the same `pq_seed` gives single-backup UX, root algorithm agility, and recovery if an exported `Root_0` leaks while `pq_seed` stays cold. This only holds if `pq_seed` itself never sits in an online signer (see [Hot Signing Keys and Signer Apps](#hot-signing-keys-and-signer-apps)): anyone holding `pq_seed` holds both `Root_0` and `Root_1` and can win the `root_epoch` race. For recovery even from **complete `pq_seed` theft**, high-security users generate `Root_1` from a **separate** offline backup. Both produce the exact same wire format.
- **`kem/{index}/{alg}`** (`index = 0, 1, ...`): derives the account's **Encryption Key** (`KEM_0`, `KEM_1`, ...), incrementing only on Encryption Key compromise or algorithm upgrade (e.g., `x-wing` → HQC hybrid).
  - **Encryption Key custody:** Because daily devices must decrypt incoming DMs, the signer hands **only the derived `KEM_k` private key** (never `pq_seed`) to devices. Because HKDF is one-way, a stolen device cannot derive `pq_seed`, `Root_0`, or `KEM_{k+1}` — and restoring your 24-word backup re-derives `KEM_0..k` to decrypt historical DMs.

### Hot Signing Keys and Signer Apps

**Hot Signing Keys are NOT derived from `pq_seed`.** Each device or app generates its own fresh Hot Signing Key (`schnorr-secp256k1` by default, or `ml-dsa-44` for PQ signing) locally and sends only its **public key** to be authorized in the key-state event.

- **Existing `npub` continuity**: For existing Nostr accounts, the user's existing `npub` becomes the **first Hot Signing Key entry** in the key-state event, so all past history verifies under `pq_id` with no separate handover event.
- **Signer apps as root custodians, `pq_seed` stays offline**: Dedicated signer apps — Amber ([NIP-55](55.md)), Clave, [NIP-46](46.md) bunkers, and desktop or home-server signers — are the recommended place to perform root operations. Signers SHOULD hold only the derived `Root_0` secret (and any derived `KEM_k` keys they provision), and MUST NOT hold `pq_seed` or `Root_1`, which stay in the offline backup. A compromised signer then leaks `Root_0` alone: the attacker can publish `root_epoch 0` updates, but cannot bump `root_epoch` without `Root_1`, and the owner's `root_epoch 1` rotation supersedes everything the attacker published. Hot Signing Keys go to apps, and nobody pastes long-lived secrets into apps. *(If a standalone app cannot use a signer protocol, a user may keep a single short-lived, expiring Hot Signing Key in a password manager rather than pre-authorizing pools of keys — never the root secret.)*
- **Signer RPCs**: Companion NIP-46 updates SHOULD add `authorize_hot_key` and `renew` RPCs (exact names TBD) so client apps can request Hot Signing Key authorization or expiry renewal directly from the user's signer. Mandatory expiry intentionally nudges users toward signer apps in a passkey-like UX where the user owns the root.

## Permanent 32-Byte Identity and Pre-Committed Root Rotation

Your permanent 32-byte identity (`pq_id`) is a genesis hash committing to **both** your initial Cold Root public key (`Root_0_pk`) **and** a hidden standby escape-hatch root key (`next_0 = SHA-256("nostr-next-root" || alg_1 || Root_1_pk)`):

```text
pq_id = SHA-256("nostr-pq-id-v1" || nonce || alg_0 || Root_0_pk || next_0)
        where nonce is the smallest byte (0x00..0xff) for which pq_id is off secp256k1
```

*(Exact canonical length-prefixing/delimiting will be pinned in the companion wire specification. If `next_0` is allowed to be omitted via a placeholder — see [Open Questions](#open-questions) #6 — omitting it MUST disable emergency root rotation altogether, since a thief holding `Root_0` could otherwise forge any rotation.)*

- **Off-curve `pq_id` (no secp256k1 private key can exist):** Roughly half of all 32-byte values are valid BIP-340 x-coordinates, and every such point has a secp256k1 private key. If `pq_id` landed on the curve, an attacker able to break secp256k1 could compute that key and sign classical events (`kind: 0` overwrites, `kind: 5` deletions, `kind: 62` vanish requests) under `pubkey = pq_id` wherever classical verification is still accepted. `pq_id` therefore MUST be off-curve: `nonce` is the smallest byte for which BIP-340 `lift_x(pq_id)` fails (i.e., the value is `≥ p` or `x^3 + 7` is a quadratic non-residue mod `p`). This takes ~2 hashes on average, once at genesis. The key-state event carries `nonce`, and verifiers MUST check both that `pq_id` is off-curve and that no smaller `nonce` yields an off-curve value, so restoring from seed always reproduces the same `pq_id`. Classical keys (on-curve) and PQ identities (off-curve) then occupy disjoint halves of the 32-byte space, letting any verifier classify a `pubkey` with no lookup. *(Same construction as Solana program-derived addresses; adopted from [PR #2575](https://github.com/nostr-protocol/nips/pull/2575).)*

- **Why SHA-256?** SHA-256 is the only primitive in this architecture that can never be rotated under the same `pq_id`. It is already used across Nostr for event IDs and OpenTimestamps, has hardware acceleration everywhere (including constrained MCUs), and its length-extension property is irrelevant for a domain-separated, length-prefixed commitment. Second-preimage resistance is the security property that matters (~$2^{128}$ under Grover). Any future hash migration happens only via a new `v2` identity type.
- **Why 32 bytes (and not shorter)?** Anything human-memorable (~8–12 bytes) can be brute-forced today with GPUs/ASICs, and even 16 bytes drops to 64-bit targeted strength under Grover's algorithm. Human naming stays at the UX layer (NIP-05, petnames, QR codes).
- **Distinct Bech32 prefix:** A 32-byte `pq_id` is an off-curve hash commitment, not a `secp256k1` public key, so it MUST NOT reuse `npub1...`. Use a distinct all-letter NIP-19 prefix (e.g., `nid1...` or `npq1...`, avoiding a trailing digit like `npub2` which renders with Bech32's `1` separator as `npub21...`).
- **Your `pq_id` NEVER changes on rotation:** Even if you rotate `Root_0 -> Root_1` (or `Root_1 -> Root_2`), you keep the **exact same 32-byte `pq_id`**, followers, `p` tags, and historical events.

### How Emergency Cold Root Rotation Works (Still One Event)

If `Root_0` is ever compromised or its algorithm is deprecated:

1. You pull your standby **`Root_1`** out of cold storage, generate a fresh standby `Root_2` (`next_1`, which may use any new algorithm available at that time), and publish an updated replaceable key-state event under your **original `pq_id`** with `root_epoch` incremented (`0 -> 1`).
2. The single replaceable event embeds the 1-step rotation receipt (`alg_0`, `Root_0_pk`, `alg_1`, `Root_1_pk`, `next_1`, signed by `Root_1` — `Root_0` does not need to sign). Any subsequent rotation (`Root_1 -> Root_2`) embeds each prior root's signed `next_k` commitment in the same replaceable event.
3. Any stranger fetches that **one** replaceable event, recomputes `next_0 = SHA-256("nostr-next-root" || alg_1 || Root_1_pk)`, checks `SHA-256("nostr-pq-id-v1" || nonce || alg_0 || Root_0_pk || next_0) == pq_id` (with the off-curve `nonce` rule above), and verifies `Root_1`'s signatures (and any chained `next_k` steps).
4. **`root_epoch` strictly overrides `seq`**: even if a thief with `Root_0` spams `root_epoch: 0, seq: 9999999`, a valid `root_epoch: 1` event signed by `Root_1` permanently supersedes and kills `Root_0` everywhere. And because `Root_1_pk` was never exposed publicly before rotation (only its SHA-256 hash), `Root_1` has zero public-key exposure while in standby.

## Single Replaceable Key-State Event (No Relay Chains)

An account's entire key state — active Hot Signing Keys, cleanly retired Hot Signing Keys, Encryption Key, optional policy tags, and any rare root-rotation receipts — lives in **one single replaceable event** (`kind: 10xxx` TBD, e.g., extending `kind: 10203` from PR #2434):

```json
{
  "kind": 10203,
  "pubkey": "<32-byte hex: existing secp256k1 pubkey in Phases 1-2, or pq_id in Phase 3>",
  "created_at": 1796292000,
  "tags": [
    ["v", "nostr-pq/v1"],
    ["pq_id", "<32-byte hex off-curve genesis commitment>", "<1-byte hex nonce>"],
    ["root_epoch", "0"],
    ["seq", "4"],
    ["root", "slh-dsa-sha2-256s", "<base64 current root_pk>"],
    ["next_root", "<32-byte hex SHA-256 commitment to offline next root_pk>"],
    ["kem", "x-wing", "<base64 encryption pk>"],
    ["hot", "<8-byte hex key_id>", "schnorr-secp256k1", "<base64 32-byte existing npub>", "active", "<mandatory exp>"],
    ["hot", "<8-byte hex key_id>", "schnorr-secp256k1", "<base64 32-byte device pk>", "active", "<mandatory exp>"],
    ["hot", "<8-byte hex key_id>", "ml-dsa-44", "<base64 opt-in pq device pk>", "active", "<optional exp>"],
    ["hot", "<8-byte hex key_id>", "schnorr-secp256k1", "<base64 32-byte old pk>", "retired", "<retired_at>"],
    ["rootsig", "slh-dsa-sha2-256s", "<base64 Cold Root signature binding event fields>"]
  ],
  "content": "",
  "sig": "<64-byte hex secp256k1 signature (Phases 1-2; omitted/replaced in Phase 3)>"
}
```

### Active, Retired, and Revoked Hot Signing Keys

- **`active`**: Currently authorized to sign new events. Classical (`schnorr-secp256k1`) Hot Signing Keys MUST include an `exp` timestamp (see [Expiry, Renewal, and History Verification](#expiry-renewal-and-history-verification)).
- **`retired`** *(with `retired_at`)*: Cleanly retired old devices stay in the replaceable event so clients scrolling back into history can still locate old keys from one fetch. Because `created_at` is self-asserted, `retired` assumes the old device's private key was securely wiped; if compromise is ever suspected later, move the key to `revoked` with a `revoked_at` timestamp.
- **Compromised / revoked keys** *(with `revoked_at`)*: Explicitly marked `revoked` with a `revoked_at` timestamp and MUST remain in the key-state event rather than being dropped — the History Verification Rule needs each key's public key and revocation time to decide whether OTS-anchored historical events predate its compromise. *(For long-lived accounts with many retired or revoked PQ keys, the companion spec may define optional archival pruning beyond the OTS-relevant horizon.)*
- **Size math**: An `slh-dsa-sha2-256s` base event (root + ~39.7 KB base64 `rootsig` + `x-wing` Encryption Key) is ~42 KB. Each `schnorr-secp256k1` Hot Signing Key (32 B pk) adds only ~150 bytes — the root signature dominates completely: **3 devices ≈ 42.5 KB**, **30 devices ≈ 46.5 KB**, and **50 devices ≈ 49.5 KB** (~2.5% of a 2 MiB relay event limit). Opt-in `ml-dsa-44` Hot Signing Keys add ~1.8 KB base64 each (**3 devices ≈ 48 KB**, **30 devices ≈ 96 KB**).

### OpenTimestamps Anchoring

Key-state events SHOULD be OpenTimestamps-anchored using the signature-bound v2 attestation profile ([NIP-03](03.md) / [PR #2569](https://github.com/nostr-protocol/nips/pull/2569): `SHA-256("nostr-ots-v2" || id || sig)`), since v1's `id`-only digest is vulnerable to pre-stamp forgery. Anchoring is especially important for the initial `npub -> pq_id` binding in Phase 1, proving the binding predates any `secp256k1` break, and strengthens rollback protection alongside monotonic `(root_epoch, seq)`.

### Key-State Availability and Freshness

- **Host anywhere**: Because the key-state event is self-certifying (it verifies directly against `pq_id`), it MAY be hosted anywhere — NIP-65 outbox relays, NIP-05 `.well-known`, or Blossom (by content hash). Hosts can withhold it, but cannot forge it.
- **Freshness hint (`ks`)**: Starting in Phase 2, outgoing events SHOULD carry a small freshness tag `["ks", "<root_epoch>:<seq>"]`. Any client seeing a higher `(root_epoch, seq)` referenced knows its cached key-state is stale and refetches it. The owner's legitimate events therefore advertise revocations automatically even if an attacker's events omit or lag `ks`.
- **Cross-source consistency & fork detection**: Clients SHOULD fetch the key-state from at least two independent sources (relays or hosts) and prefer the highest valid `(root_epoch, seq)`. If a client observes two validly `rootsig`-signed states with the **same `(root_epoch, seq)`** but different content, it MUST treat this as a **fork signal** — surfacing a warning and deferring high-value actions until a higher `root_epoch` resolves it.
- **No downgrade, ignore invalid replacements**: Clients MUST NOT replace a cached, verified key-state with one carrying a lower `(root_epoch, seq)` or an invalid `rootsig`, regardless of `created_at`. In Phases 1–2 an attacker who breaks `secp256k1` cannot forge a key-state event (the Cold Root is post-quantum), but can overwrite the real one on legacy relays with a junk event under the classical outer `sig`. Clients treat that as unavailability, not a state change, and fall back to cached state and other hosts (`.well-known`, Blossom, directory relays) until Phase 3 relays enforce `rootsig` on replacement.
- **Remaining risk**: A host or network attacker can still **withhold revocations** from an isolated client that never sees the owner's newer events. This remaining risk is bounded by mandatory `exp` on classical Hot Signing Keys.

## Expiry, Renewal, and History Verification

Nostr has no global consensus, so this architecture intentionally has **no global kill switch or tripwire event**. Instead, classical Hot Signing Keys are bounded and retired through three local, time-based layers:

1. **Mandatory `exp` on classical Hot Signing Keys**: Every `schnorr-secp256k1` Hot Signing Key MUST carry an expiry timestamp (Unix seconds as a string in the tag's final field; MUST be ≤ 12 months from authorization). Active classical Hot Signing Keys SHOULD share one equal `exp` value so a single renewal covers all devices. If ECC breaks, an attacker can forge with a classical Hot Signing Key only until its `exp` — they cannot extend `exp`, because the Cold Root is post-quantum.
2. **Per-user root-signed policy tag (`hot_min`)**: Any user can opt into PQ-only signing immediately by adding `["hot_min", "ml-dsa-44"]` to their key-state event. A key-state event carrying `hot_min` MUST NOT contain `active` classical Hot Signing Keys, and classical-key events whose verifiable creation (per the History Verification Rule) postdates the `hot_min` state MUST be rejected. Because the Cold Root signs it, an attacker with a broken ECC key cannot undo it.
3. **Client-enforced sunset date**: The specification defines a sunset date (TBD) after which `schnorr-secp256k1` Hot Signing Keys MUST NOT be authorized. Future spec amendments can move the date as threat assessments evolve, and clients enforce it locally — the same way browsers retired SHA-1 certificates.

### Renewal

- **One root signature for all devices**: To renew before `exp`, the Cold Root publishes a new key-state event with the **same Hot Signing Keys**, an extended `exp`, `seq + 1`, and a fresh `rootsig` — just one root signature regardless of how many devices the user has.
- **Piggyback on routine updates**: Any other root-signed update (adding or revoking a device, rotating the Encryption Key) SHOULD bump `exp` at the same time.
- **Key rotation at renewal is optional hygiene**: Renewal extends trust in the same Hot Signing Keys; swapping in fresh Hot Signing Keys during renewal is optional.
- **Lapsed expiry**: If renewal lapses, new events from expired Hot Signing Keys are rejected, but the user's identity (`pq_id`) is completely unaffected — publishing a late renewal immediately restores operation. Clients SHOULD warn users 2–4 weeks before `exp` and MAY display events from recently expired, unrevoked keys with a warning during a short grace window.

### History Verification Rule

Because Nostr's `created_at` is self-asserted by the author:

- **Live events**: Valid if the receiving client's clock is before the Hot Signing Key's `exp` and before any sunset date for its algorithm.
- **Historical events signed with a classical algorithm**: Shown as **verified** only if OpenTimestamps-anchored before the algorithm's sunset date, the key's revocation, or its `exp`. Otherwise shown as **unverified** *(not invalid)*.

## Daily Events

- **With default `schnorr-secp256k1` Hot Signing Keys**: Daily events carry standard 64-byte BIP-340 Schnorr signatures (zero PQ signature overhead on the wire today) plus, starting in Phase 2, the small `["ks", "<root_epoch>:<seq>"]` freshness tag. *(See [Open Questions](#open-questions) #1 for how Phases 1–2 handle `pubkey` vs. `pq_id` on legacy relays.)*
- **With opt-in `ml-dsa-44` Hot Signing Keys** *(usable today, and mandatory after `hot_min` or sunset)*: Once an account's key-state event is cached, daily events never carry a 1.3 KB public key. `pubkey` remains the permanent 32-byte identity, and the PQ signature tag carries only the 8-byte `key_id` plus the `ml-dsa-44` signature (~3.2 KB base64):

```json
["pqsig", "<8-byte hex key_id>", "ml-dsa-44", "<base64 signature over signing transcript>"]
```

### Non-Circular Signing Transcript and `key_id`

- **Signing transcript**: Because `pqsig` and `rootsig` sit inside `tags` in Phases 1–2, neither can sign the final NIP-01 `id` directly. Both MUST sign a domain-separated transcript computed over the canonical event with **all `pqsig` and `rootsig` tags stripped** (avoiding mutual circularity if both appear), binding purpose (`root` vs. `hot`), algorithm, and (for `pqsig`) `key_id`. Exact byte framing is pinned in the companion wire spec.
- **`key_id` semantics**: `key_id` is a deterministic 8-byte hash hint derived from `(alg, pk)` (lowercase hex on the wire). It is a per-identity lookup hint only — verifiers MUST always verify against the full public key from the key-state event, and a key-state event containing duplicate `key_id`s MUST be rejected.

If a phone is stolen or an app leaks its Hot Signing Key, the Cold Root publishes `seq + 1` marking that `key_id` as `revoked` with `revoked_at`. Your identity, followers, and history remain intact.

## Phased Rollout

### Phase 1: Key Binding and Standard X-Wing Encryption *(Zero Relay Changes)*

Works on **unmodified NIP-01 relays** today (targeting ≥ 2 MiB relay event limits across the network):

1. **Publish the OTS-anchored, dual-signed key-state event** under the user's existing `npub1...` (with the existing `npub` as the first `schnorr-secp256k1` Hot Signing Key, counter-signed by `rootsig` as proof of possession). Clients and Web-of-Trust indexers pin `npub1 -> (pq_id, root_pk, root_epoch, seq)` while `secp256k1` is intact.
2. **Standard X-Wing Encryption (DMs and Welcomes)**: Senders fetch the recipient's published `x-wing` Encryption Key, run standard IETF CFRG X-Wing encapsulation (`ML-KEM-768 + X25519` with its SHA3-256 combiner — no extra NIP-44 `secp256k1` ECDH combiner), and prepend the 1,120-byte KEM ciphertext inside the encrypted envelope. Sender authentication continues to come from the signed seal (NIP-17 / NIP-59). The companion Phase 1 envelope spec MUST pin the X-Wing draft revision, KDF/AEAD construction, fresh nonce per message, and AAD binding at minimum the recipient's KEM public key, KEM ciphertext, and algorithm ID (without binding a sender static key in outer NIP-59 gift wraps, preserving sender privacy). Immediately stops HNDL for NIP-17 DMs, NIP-59 gift wraps, and encrypted group invitations (e.g., Marmot/MLS Welcomes).
3. **Signer app updates (NIP-46, NIP-55, Clave, NIP-07, NIP-49)**: Signers perform root operations with `Root_0` (never holding `pq_seed` or `Root_1`), expose `authorize_hot_key` and `renew` RPCs, and provision derived Encryption Keys and Hot Signing Keys to apps.

### Phase 2: Key-State Enforcement and Opt-In PQ Signing *(Soft Transition on Existing Relays)*

1. Upgraded clients attach `["ks", "<root_epoch>:<seq>"]` to outgoing events, enforce `exp`, `hot_min`, and the classical sunset date locally, and attach `pqsig` for accounts using `ml-dsa-44` Hot Signing Keys (prioritizing identity-critical replaceable events first: `kind: 0`, `3`, `10002`, `10050`, `10203`, KeyPackages, backup pointers, NIP-46 RPCs).
2. **Legacy relays** continue validating the classical `sig` unchanged.
3. **Upgraded clients** verify key-state updates via `(root_epoch, seq)` monotonicity, `rootsig`, and OTS anchoring, rejecting unauthenticated key-state overwrites and expired/revoked Hot Signing Keys.

### Phase 3: Native PQ Relays and Media Servers *(NIP-01 v2 / BUD-11 v2)*

1. **Relays** cache each active writer's single replaceable key-state event (writers push it on first connect if absent), enforce monotonic `(root_epoch, seq)` and `rootsig` on key-state updates, enforce `exp` / `hot_min` / sunset, and validate Hot Signing Key signatures directly (`schnorr-secp256k1` until sunset, `ml-dsa-44` thereafter) — closing relay-level overwrite DoS if `secp256k1` breaks.
2. **PQ-native accounts** (`nid1...` / `npq1...`) operate with no legacy `secp256k1` identity key at all. Because every `pq_id` is off-curve, relays and clients MUST reject classical Schnorr signatures whose `pubkey` is off-curve, distinguishing classical and PQ authors without any lookup.
3. **Blossom servers (BUD-11 v2)** verify Hot Signing Key authorization tokens for uploads and deletes.

## Security Boundaries by Phase

| Phase | DM / Gift-Wrap HNDL | Identity, Rotation & Recovery Anchor | Client Impersonation (if `secp256k1` breaks) | Relay Overwrite / Delete DoS | Relay Changes Needed |
| --- | --- | --- | --- | --- | --- |
| Today | Vulnerable | Vulnerable (identity burned on leak) | Vulnerable | Vulnerable | None |
| **Phase 1** | **PQ-Protected** (`x-wing`) | **PQ-Protected** (`slh-dsa-sha2-256s` + `pq_id` + OTS) | Classical *(bounded by `exp`)* | Classical | **None** |
| **Phase 2** | **PQ-Protected** (`x-wing`) | **PQ-Protected** | Classical with `schnorr` *(bounded by `exp`)*; **PQ-Protected** once on `ml-dsa-44` (`hot_min` or sunset) | Classical | **None** |
| **Phase 3** | **PQ-Protected** (`x-wing`) | **PQ-Protected** | Classical until sunset; **PQ-Protected** on `ml-dsa-44` *(including cold first contact)* | **PQ-Protected** (on `ml-dsa-44` / key-state updates) | **Yes** |

*Note: Legacy (non-PQ-aware) clients remain vulnerable indefinitely; `exp`, `hot_min`, and the classical sunset date bind only upgraded verifiers.*

## Privacy Considerations

- **Device and signer linkage**: Each Hot Signing Key's `key_id` publicly links events it signs across kinds and relays. Sharing one Hot Signing Key across apps via a signer links those apps' activity; per-device keys trade linkage for clean revocation.
- **Rotation metadata**: The `ks` freshness tag and key-state updates expose rotation, renewal, and revocation timing to relays. Clients MAY omit `ks` on events where relay-level metadata sensitivity outweighs freshness signaling.
- **Public upgrade status**: Whether an account uses PQ keys, `hot_min`, or classical Hot Signing Keys is publicly readable from the key-state event.
- **Public by construction**: Key-state events are meant to be mirrored anywhere and fetched by anyone — human-identifying labels (device names, locations, signer endpoints) SHOULD NOT be placed in their tags.

## Limitations

- **No forward secrecy for static-KEM NIP-17 DMs**: NIP-17 direct messages encrypted to a published static `x-wing` Encryption Key do **not** provide forward secrecy (if a device leaks `KEM_k`, past messages encrypted to `KEM_k` can be decrypted). This tradeoff is deliberate to keep stateless async DMs simple. Use MLS-based protocols such as **Marmot** when forward secrecy and post-compromise security are required.

## Relationship to Existing Work

- **[nips#1971](https://github.com/nostr-protocol/nips/issues/1971)** (*NIP-44: post-quantum security*): Phase 1 addresses key derivation, key discovery, and hybrid encryption directly.
- **[PR #2434](https://github.com/nostr-protocol/nips/pull/2434)** (*Post-Quantum Identity Keys, `kind: 10203`*): Shares the sibling BIP-39 derivation rule and proof-of-possession reasoning, but uses `ML-KEM-1024` combined with classical NIP-44 ECDH and `ML-DSA-87`. This architecture uses standard `x-wing` with no custom combiner, a hash-based `slh-dsa-sha2-256s` Cold Root, a permanent 32-byte `pq_id` with pre-committed root rotation, rotatable Hot Signing Keys (`schnorr-secp256k1` default, `ml-dsa-44` opt-in/successor), time-based expiry/sunset, and OTS anchoring.
- **[PR #2185](https://github.com/nostr-protocol/nips/pull/2185)** (*Add NIP for PQ*): Focuses on `ML-DSA-44` event signatures without key binding or encryption; overlaps Phases 2–3 and should be reconciled on signature encoding.
- **[PR #2424](https://github.com/nostr-protocol/nips/pull/2424)** (*NIP-A1: Key Set Declaration*): Shares the mutual-attestation principle preventing unilateral key hijacking.
- **[PR #2567](https://github.com/nostr-protocol/nips/pull/2567)** (*NIP-PQ: Tabula Rasa*): Explores a clean-break binary protocol with a fixed cutoff date as an alternative to phased JSON migration.
- **[NIP-03](03.md) / [PR #2569](https://github.com/nostr-protocol/nips/pull/2569)** (*OpenTimestamps Attestations for Events*): Signature-bound v2 OTS digests used to anchor key-state events and verify historical classical events.
- **Marmot / MLS group messaging**: Protocols running PQ MLS (`ML-KEM` + `ML-DSA`) can anchor their account-to-leaf authorization proofs (`account-identity-proof-v3`) directly to the PQ identity declared here, and provide forward secrecy and post-compromise security beyond static-KEM NIP-17 DMs.

## Open Questions

1. **Phase 1–2 legacy relay compatibility with Schnorr Hot Signing Keys**: Legacy NIP-01 relays verify `sig` directly against `pubkey`, and `pq_id` is not a curve point. Two options are under consideration:
   - *(a)* Only the existing `npub` Hot Signing Key signs events in Phases 1–2 (simple and compatible with all legacy clients, but defers per-device rotation until Phase 3); or
   - *(b)* Each device signs with its own Hot Signing Key in `pubkey` plus a `["pq_id", ...]` tag, which upgraded clients aggregate under one identity (enables per-device rotation immediately, but legacy clients see one account per device).
2. **Root custody model**: `pq_seed` and `Root_1` stay offline and signers hold only `Root_0` (see [Hot Signing Keys and Signer Apps](#hot-signing-keys-and-signer-apps)). Open: should signers go further and hold only a delegated key that can authorize and renew Hot Signing Keys but cannot sign `root_epoch`-level changes, keeping `Root_0` offline too?
3. **Default `exp` duration and classical sunset date**: What default `exp` window (e.g., 6 vs. 12 months) and initial sunset date for `schnorr-secp256k1` Hot Signing Keys should the spec set?
4. **NIP-19 prefixes and NIP-49 v2**: Which all-letter Bech32 prefixes (`nid1...` / `npq1...` for 32-byte `pq_id`; `npqsec1...` for independent 32-byte `pq_seed`), and how should NIP-49 `ncryptsec` v2 bundle `nsec + pq_seed` for raw-key users?
5. **Key-state kind**: Reuse and extend `kind: 10203` from PR #2434 (keeping Phase 1 unified), or allocate a new kind?
6. **Pre-rotation (`next_root`)**: Require `next_root` at `pq_id` genesis (maximum recovery protection) or allow omitting it for simpler single-seed users (still getting full Hot Signing Key rotation)?
