NIP-XX
======

Post-Quantum Identity Attestation (PQAI)
----------------------------------------

`draft` `optional`

This NIP lets an existing Nostr account (its `secp256k1` `npub`) bind itself to a **post-quantum (PQ) public key** in one event, with two signatures — one from the `npub` key, one from the PQ key — and an OpenTimestamps anchor showing the binding existed before `secp256k1` was broken. It adds one event kind, changes nothing about events, relays, encryption or identity, and works on unmodified NIP-01 relays.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119.

## Motivation

A Nostr account's identity, event signatures and encryption all rest on one `secp256k1` keypair. That leaves a gap that cannot be patched after the fact:

- **There is no way to say "this `npub` also has this PQ key".** Nothing in NIP-01 relates a `secp256k1` key to a PQ key.
- **Any binding made later is worthless.** Once quantum computers (or a new classical attack) break `secp256k1`, anyone can compute any `npub`'s private key and publish valid events, including a fresh binding naming their own PQ key. A record is only evidence if it provably predates the break.

So the primitive has to be small and timestamped: two signatures (both keys consent to the binding) plus a timestamp nobody can backdate (OpenTimestamps). That is all this NIP does.

Out of scope, and left to separate NIPs: encryption (NIP-44/NIP-59), signing daily events with PQ keys, per-device hot keys, key rotation, revocations and recovery. This NIP defines only the npub ↔ PQ key binding.

## Constants

The kind number appears only in this table; everything else refers to `KIND_ATTESTATION`.

| Constant | Value | Meaning |
| --- | --- | --- |
| `KIND_ATTESTATION` | `3941` | Attestation event kind. **Provisional:** chosen in the regular range (NIP-01 `1000 ≤ n < 10000`), so every version is kept by relays. |
| `VERSION_TAG` | `nostr-pq-attest/v1` | Value of the `v` tag. |
| `CTX` | `nostr-pq-attest-v1` | FIPS 205 context string for every signature in this NIP. |
| `MAX_CHAIN` | `32` | Maximum number of `prev` links a verifier will follow. |
| `MAX_INT` | `9007199254740991` (2⁵³ − 1) | Maximum value of every decimal integer in this NIP. |

## Encodings

- **Hex** (`pubkey`, `id`, `sig`, `prev`): lowercase, exactly the field's length (64 characters for 32 bytes, 128 for `sig`). Uppercase, `0x` prefixes and whitespace MUST be rejected.
- **Base64** (every public key and signature in tags): MUST be RFC 4648 §4 standard alphabet **with `=` padding**, and canonical. Decoders MUST reject a string that contains anything outside `[A-Za-z0-9+/=]`, whose length isn't a multiple of 4, that doesn't re-encode to itself (this rejects non-zero trailing bits), or whose decoded length isn't exactly the length its algorithm requires.
- **Decimal integers**: `^(0|[1-9][0-9]*)$`, value ≤ `MAX_INT`. Timestamps are Unix seconds.
- **NIP-01 serialization.** Every hash over an event uses `serialize(pubkey, created_at, kind, tags, content)`: the compact UTF-8 JSON array `[0,pubkey,created_at,kind,tags,content]`, exactly as `JSON.stringify` and `serde_json::to_string` produce it. C0 control characters other than `\b \t \n \f \r` are escaped as `\u00XX` with lowercase hex; `/`, U+007F, U+2028 and U+2029 are not escaped. An event whose strings contain an unpaired UTF-16 surrogate is invalid.

## Algorithms

Every `pq` / `pq_prev` tag carries its algorithm, so a future version can add more. This version defines one family:

| Wire name | Standard | Public key | Signature | Base64 pk / sig chars | Status |
| --- | --- | ---: | ---: | ---: | --- |
| `slh-dsa-sha2-256s` | FIPS 205, pure, `CTX` | 64 B | 29,792 B | 88 / 39,724 | required |
| `slh-dsa-sha2-128s` | FIPS 205, pure, `CTX` | 32 B | 7,856 B | 44 / 10,476 | optional |

- **Required** algorithms MUST be implemented by every verifier. **Optional** ones MAY be implemented; an attestation naming an unimplemented algorithm is reported as unverified, not invalid.
- Algorithm names match `^[a-z0-9-]{1,32}$` and appear in hash inputs as their ASCII bytes.
- New algorithms are added by amendment (or a new `VERSION_TAG` if the format changes).

**Why SLH-DSA.** It rests only on SHA-2 — no lattice or elliptic-curve assumption — and is standardized (FIPS 205), which is also the direction Bitcoin's post-quantum work has leaned (hash-based signatures). `slh-dsa-sha2-256s` sits at NIST Category 5, matching the 256-bit seed and a key meant to outlive `secp256k1`; `slh-dsa-sha2-128s` exists for size-constrained uses. Signing happens once per attestation, so timing is irrelevant; the cost is size (~40 KB for 256s, ~10.7 KB for 128s), which fits relay defaults (e.g. strfry's 65,536-byte limit). Verifying is pure hashing: ~0.2 ms natively, ~1 ms in a browser or on a phone.

## Framing

Every signed message in this NIP is built with one function. `‖` is byte concatenation; `u32be` is a 4-byte big-endian integer.

```text
enc(x_1, …, x_n) = u32be(len(x_1)) ‖ x_1 ‖ … ‖ u32be(len(x_n)) ‖ x_n
```

## Key Derivation

An attestation only carries the PQ public key, so verifying one never depends on how that key was generated. For backup and restore, this section defines how a 24-word BIP-39 mnemonic deterministically produces the key — including the mnemonic already used for the account's `npub` under [NIP-06](06.md). An implementation MAY support this derivation; if it does, it MUST produce exactly these values.

`n` is the security parameter of the algorithm: 16 for `slh-dsa-sha2-128s`, 32 for `slh-dsa-sha2-256s`.

1. **Mnemonic.** A canonical BIP-39 English phrase: 24 words, lowercase, separated by single spaces, NFKD-normalized. Phrases of 12 to 21 words MUST be refused: 128 bits of entropy is too weak for a key meant to outlive `secp256k1` under Grover's algorithm. The optional BIP-39 passphrase is the same NFKD-normalized passphrase NIP-06 would use for that mnemonic (empty by default).
2. **BIP-39 seed** (64 bytes):
   ```text
   bip39_seed = PBKDF2-HMAC-SHA512(NFKD(mnemonic), NFKD("mnemonic" ‖ passphrase), 2048, 64)
   ```
3. **PQ seed** (`3n` bytes):
   ```text
   pq_seed = HKDF-SHA512(ikm = bip39_seed, salt = "nostr-pq-attest/v1",
                         info = enc("nostr-pq-attest-v1/pq-seed", alg), L = 3n)
   ```
   `info` is the NIP-XX [framing](#framing) `enc()` of the ASCII label and the ASCII algorithm name, so the same phrase yields an independent key for each algorithm. `salt` is the ASCII bytes `nostr-pq-attest/v1`. HKDF is [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869) with HMAC-SHA-512.
4. **Key pair** (FIPS 205). Split `pq_seed` into three equal `n`-byte parts and call `SLH-DSA.KeyGen_internal`:
   ```text
   SK.seed = pq_seed[0  : n  ]    SK.prf = pq_seed[n  : 2n ]    PK.seed = pq_seed[2n : 3n ]
   (PK.seed, PK.root) = SLH-DSA.KeyGen_internal(SK.seed, SK.prf, PK.seed)
   ```
   `pk` in the `pq` tag is the full public key `PK.seed ‖ PK.root` (`2n` bytes); the secret key is the FIPS 205 expanded secret key.

**Sibling of NIP-06.** Using an existing NIP-06 mnemonic is supported: the same `bip39_seed` is used by BIP-32 for the `nsec` and by the HKDF above for the PQ key. The two derivations are separate one-way functions with distinct labels, so neither key reveals the other. A PQ key MUST NOT be derived from the `nsec` or any BIP-32 child key of the seed: whoever holds that child can derive the PQ key. Reusing one mnemonic means one backup covers both keys, and a leaked phrase exposes both; a separate 24-word phrase gives custody isolation and SHOULD be used when the npub phrase is used hot on multiple devices.

When no mnemonic is used, the `3n`-byte seed MUST come from a CSPRNG and be backed up in full.

### Test Vector

Mnemonic: `abandon` ×23 + `art` (24 words, empty passphrase). BIP-39 seed: `408b285c123836004f4b8842c89324c1f01382450c0d439af345ba7fc49acf705489c6fc77dbd4e3dc1dd8cc6bc9f043db8ada1e243c4a0eafb290d399480840`.

- `slh-dsa-sha2-256s` (`n = 32`):
  - `pq_seed`: `fa0e956ee1d18c744fb79455b50f6cb9bc7d1aa67bf7fe59362dc2b9b60a7bdff6dfc961a6e6f1b79f3c7995282eac6e34c7815f0a4103b9c3d3ec43a8636ec83eddb0a573d86c8e2d88ae835b2f75baa5b18c4c1db3a68c204b4e8c5711ded0`
  - `pq` pk: `3eddb0a573d86c8e2d88ae835b2f75baa5b18c4c1db3a68c204b4e8c5711ded09ec68b8b116f0f3f0d2797b1d41029fec1e3da230f867bf02abe449d2613591d`
  - base64 pk: `Pt2wpXPYbI4tiK6DWy91uqWxjEwds6aMIEtOjFcR3tCexouLEW8PPw0nl7HUECn+wePaIw+Ge/AqvkSdJhNZHQ==`
- `slh-dsa-sha2-128s` (`n = 16`):
  - `pq_seed`: `3a44450d4efac1f61b3ae8ad7ac52f2d77c81de562865c0e46c46de4784250173a6f9fbec4dabd8b437d1be47bb9431e`
  - `pq` pk: `3a6f9fbec4dabd8b437d1be47bb9431e2971262eb8a66fa1a55bbdcde0a5afdf`
  - base64 pk: `Om+fvsTavYtDfRvke7lDHilxJi64pm+hpVu9zeClr98=`

## Attestation Event

An attestation for account `npub` is one **regular** event: it is never replaced, so every version stays on relays and can be referenced by id.

### Envelope

- `kind`: `KIND_ATTESTATION`
- `pubkey`: the `secp256k1` account being bound (`npub`, hex)
- `created_at`: when the binding was made
- `content`: `""`
- `sig`: the ordinary NIP-01 BIP-340 signature by `pubkey`. This is the **classical half** of the two-way binding.

### Tags

Tags MUST appear in exactly this order, with exactly these element counts. Any other tag, order, count, or non-canonical encoding MUST be rejected: an ignored unknown tag could carry a security rule that old verifiers silently drop, so extensions change `VERSION_TAG`.

| Tag | Count | Rules |
| --- | --- | --- |
| `["v", "nostr-pq-attest/v1"]` | 1 | |
| `["prev", <hex 64>]` | 0 or 1 | event id of the previous attestation in this chain; absent for a genesis attestation |
| `["pq", <alg>, <b64 pk>]` | 1 | the current PQ public key |
| `["pq_prev", <alg>, <b64 pk>]` | 0 or 1 | the predecessor's `pq` key; present iff `prev` is present |
| `["pq_sig", <b64 sig>]` | 1 | signature by the `pq` key |
| `["pq_prev_sig", <b64 sig>]` | 0 or 1 | signature by the `pq_prev` key; present iff `prev` is present |

`pq`, `pq_prev`, `pq_sig` and `pq_prev_sig` MUST each be well-formed: `alg` a known algorithm, `pk`/`sig` the exact byte length for that algorithm, canonical base64. No other tag is allowed.

## Signing Transcripts

`pq_sig` and `pq_prev_sig` live inside `tags`, so neither can sign the final event `id` (the id hashes the tags, including the signatures). Instead both sign a digest of the event minus the signature-bearing tags:

```text
tags' = E.tags without any tag named "pq_sig" or "pq_prev_sig" (order of the rest preserved)
D     = SHA-256(serialize(E.pubkey, E.created_at, E.kind, tags', E.content))
M(alg, pk) = enc("nostr-pq-attest-v1/sig", alg, pk, D)
sig   = Sign(sk, M(alg, pk), ctx = CTX)        (FIPS 205 pure SLH-DSA)
```

- For `pq_sig`, `alg`/`pk` are the `pq` tag's; for `pq_prev_sig`, the `pq_prev` tag's.
- `pk` is the raw public-key bytes; `alg` is its ASCII wire name.
- `D` covers `v`, `prev`, both PQ keys, `pubkey`, `created_at` and `kind` — everything except the signatures themselves. Both keys therefore attest to the *same* binding, and `pq_prev_sig` covers the new `pq` key.
- **Order:** build the event without `pq_sig` / `pq_prev_sig`, compute `D` and `M`, sign, append the signature tags (`pq_sig` then `pq_prev_sig`), then compute `id` and the outer BIP-340 `sig`.
- Signers MUST use hedged signing (fresh randomness). Verifiers MUST NOT assume deterministic signatures.

### Examples

Genesis:

```json
{
  "kind": 3941,
  "pubkey": "<hex 64: the npub being bound>",
  "created_at": 1796292000,
  "tags": [
    ["v", "nostr-pq-attest/v1"],
    ["pq", "slh-dsa-sha2-256s", "<b64 64 B>"],
    ["pq_sig", "<b64 29,792 B>"]
  ],
  "content": "",
  "id": "<hex 64>",
  "sig": "<hex 128: BIP-340 by pubkey>"
}
```

Update (switch to a new PQ key / algorithm):

```json
{
  "kind": 3941,
  "pubkey": "<hex 64: same npub>",
  "created_at": 1800000000,
  "tags": [
    ["v", "nostr-pq-attest/v1"],
    ["prev", "<hex 64: previous attestation id>"],
    ["pq", "slh-dsa-sha2-128s", "<b64 32 B>"],
    ["pq_prev", "slh-dsa-sha2-256s", "<b64 64 B>"],
    ["pq_sig", "<b64 7,856 B>"],
    ["pq_prev_sig", "<b64 29,792 B>"]
  ],
  "content": "",
  "id": "<hex 64>",
  "sig": "<hex 128: BIP-340 by pubkey>"
}
```

**Sizes.** A genesis attestation is about 40.4 KB with `slh-dsa-sha2-256s` and 10.7 KB with `slh-dsa-sha2-128s`. Updates add the predecessor key and signature. Each attestation is fetched only when a client cares about that account's PQ binding; it is not attached to every profile fetch.

## Verifying an Attestation

### Stateless validity

An attestation `E` is valid when all of the following hold (any order; cheap checks first is sensible):

1. **NIP-01:** `E` is a JSON object with string `id`, `pubkey`, `sig` and `content`, integer `created_at` in `0 … MAX_INT`, integer `kind` in `0 … 65535`, and `tags` an array of non-empty arrays of strings, with no unpaired surrogates. Verifiers SHOULD also reject unknown or repeated keys and integers written with a sign, fraction or exponent. `id` is canonical and matches the serialization; `pubkey` is a valid x-only point; `sig` verifies.
2. `kind == KIND_ATTESTATION` and `content == ""`.
3. The tags follow [Tags](#tags) exactly: names, order, counts and element counts, then each value's encoding and allowed algorithm, with `prev` present iff `pq_prev` and `pq_prev_sig` are present.
4. `pq_sig` verifies under `pq` with the algorithm in the `pq` tag's `alg`; if that algorithm is unimplemented the result is `unsupported` (not invalid). `pq_prev_sig`, if present, verifies under `pq_prev`.
5. If `prev` is present: the event it names MUST be a valid attestation with the same `pubkey` and `kind`, whose `pq` tag equals this event's `pq_prev`, and its chain MUST be valid; a chain MUST NOT exceed `MAX_CHAIN` links.

### Choosing the binding

A client keeps, per `npub`, the accepted attestation **chain**. A **genesis** is an attestation with no `prev`; a **successor** is any attestation whose `prev` links back to it.

An **anchor** for an attestation `E` is a NIP-03 `kind: 1040` event whose OTS proof (see below) confirms the digest `SHA-256(E.id ‖ E.sig)` to a Bitcoin block, with block time `T(E)`. The anchor may be published by anyone.

For each candidate attestation or chain, from any source:

1. If it is not valid: reject it.
2. If there is no accepted chain: accept the candidate. It is **verified** if its genesis is anchored, otherwise **provisional** (`TOFU`) and clients SHOULD warn.
3. A chain whose genesis is anchored outranks any with an unanchored genesis.
4. Between two anchored genesis attestations with different content, the one with the **earliest `T`** wins; if `T` is equal, the smaller `id` (byte order) wins. The other MUST be shown as an equivocation (a possible post-break forgery) — clients SHOULD warn and treat the binding as contested.
5. A successor is accepted only if it extends the accepted chain (its `prev` chain reaches the accepted genesis) and is valid. If the chain has two different valid successors for the same `prev`, treat it as a fork and warn, preferring the earlier `created_at` then the smaller `id`; do not silently pick one.

Clients SHOULD fetch every attestation for the account (`{"kinds": [KIND_ATTESTATION], "authors": [npub]}`) and every anchor referencing them (`{"kinds": [1040], "#e": [ids]}`), and validate every candidate before choosing.

**Why these rules hold up after a break.** Once `secp256k1` is broken, anyone can make a valid envelope `sig` for any `npub`. They still cannot beat an earlier anchor (Bitcoin timestamps can't be backdated) and cannot just replace the PQ key (a successor needs `pq_prev_sig`). An unanchored genesis — from anyone, before or after the break — is worth nothing once the break happens, which is why the anchor is what makes a binding real.

## OpenTimestamps Anchoring

The owner of an attestation SHOULD publish an anchor immediately after the genesis attestation (and SHOULD anchor every successor too, so the chain's history is fixed). Anchors follow NIP-03 with the [signature-bound v2 digest](https://github.com/nostr-protocol/nips/pull/2569):

```json
{
  "kind": 1040,
  "tags": [
    ["v", "2"],
    ["e", "<attestation event id>", "<relay URL>"],
    ["k", "3941"]
  ],
  "content": "<base64 .ots file>"
}
```

- The OTS starting digest MUST be the raw 32-byte `SHA-256(id ‖ sig)` — the **v2** digest, not the v1 event id. With a v1 proof (committing only to `id`), `id` excludes `sig`, so anyone could pre-stamp a forged attestation under a victim's `npub` before the break and attach the valid `secp256k1` signature afterwards; exactly the attack this NIP exists to stop. Clients MUST NOT accept v1 proofs for attestations.
- Verification follows NIP-03 / PR #2569: the proof's starting digest must equal `SHA-256(E.id ‖ E.sig)`, and `T(E)` is the time of the Bitcoin block it confirms to.
- A proof MAY be published by a third party; anchoring is permissionless, which is good — the owner can pay someone to do it.

## Updating the Binding

The genesis binding names one PQ key. To move to a new PQ key or a new algorithm, publish a successor with `prev`, `pq_prev`, `pq_prev_sig`:

- Signed by the **previous** PQ key (consent from the key being replaced), by the **new** PQ key (proof of possession), and by the `npub` key (the ordinary envelope signature).
- Both PQ signatures are over the same digest `D`, which covers both keys and `prev` (see [Signing Transcripts](#signing-transcripts)).

This is the only "rotation" in the NIP — a link back to the previous key, no epochs, no standby chain, no per-device state. It gives algorithm agility (e.g. moving from `slh-dsa-sha2-128s` to the scheme Bitcoin settles on later) without trusting a global switch.

If the PQ key is lost, the chain cannot be extended: a successor requires the previous PQ key's signature. That is deliberate — it means a post-break forger who has the `npub` key (and can sign envelopes) still cannot rebind without the PQ key. Back up the PQ key accordingly; recovery from its loss is out of scope.

## Security Boundaries

| | Today | With this NIP |
| --- | --- | --- |
| npub ↔ PQ key binding | none | two-way signed; anchored pre-break if anchored |
| Binding survives the `secp256k1` break | — | **yes**, if anchored (earliest anchor wins, chain needs PQ consent) |
| PQ key signing daily events / DMs | — | out of scope (separate NIPs) |
| Existing `secp256k1` signing | unchanged | unchanged |
| Legacy client behaviour | — | unchanged; they ignore the new kind |

## Privacy Considerations

- **Public and permanent.** An attestation is a public, signed, permanent record linking an `npub` to a PQ public key (and every update links them over time). Do not publish one for an account whose PQ capability should not be publicly associated with it.
- **Timing.** An anchor reveals approximately when the binding was made (Bitcoin block time) to anyone reading the `kind: 1040` event.

## Limitations

- **Not enforced.** Legacy clients, relays and indexers ignore this kind. It is a record for clients that choose to verify it, not a consensus rule.
- **Anchors are the trust.** Without an OTS anchor a binding is only TOFU (`provisional`), and post-break it is worthless. Unexpired/unconfirmed anchors (pending calendar attestations) do not count; only a confirmed Bitcoin attestation does.
- **No recovery or revocation.** Losing the PQ key ends the chain; this NIP defines no way to revoke a binding. Both are deliberately deferred to separate work.
- **Anchoring costs time and fees.** A Bitcoin confirmation takes ~an hour; OTS proofs must be kept reachable (the `kind: 1040` event does that).
- **One identity at a time.** This binds one `npub` to one PQ key (per the chain), not to several devices or identities.

## Relationship to Existing Work

- **[PR #2566](https://github.com/nostr-protocol/nips/pull/2566)** (NIP-XX, Post-Quantum Rotatable Identities and Hybrid Encryption): this NIP keeps its encoding conventions, framing, strict-tag validation and OTS v2 digest, and drops its key-state event, standby roots, rotation/revocation, hot keys and X-Wing encryption.
- **[PR #2434](https://github.com/nostr-protocol/nips/pull/2434)** (post-quantum identity keys, `kind: 10203`) and **[PR #2185](https://github.com/nostr-protocol/nips/pull/2185)** (ML-DSA-44 event signatures): overlapping attestation and signature proposals.
- **[PR #2424](https://github.com/nostr-protocol/nips/pull/2424)** (key set declaration) and **[PR #2575](https://github.com/nostr-protocol/nips/pull/2575)** (NIP-81, stateless PQ event signatures): mutual-consent binding and the off-curve identity-id construction.
- **[NIP-03](03.md) / [PR #2569](https://github.com/nostr-protocol/nips/pull/2569)**: v2 signature-bound OpenTimestamps digest, which this NIP depends on.
- **[nips#1971](https://github.com/nostr-protocol/nips/issues/1971)**: the discussion thread that framed the PQ problem.

## Open Questions

1. **Kind number.** `3941` is provisional (unused, regular range). Should this extend #2434's `kind: 10203` instead, or get its own kind?
2. **Default SLH-DSA parameter.** `slh-dsa-sha2-256s` (Category 5, ~40 KB event) or `slh-dsa-sha2-128s` (~10.7 KB) as the required default? A 40 KB attestation fits strfry's 65,536-byte limit but a client cannot fetch many cheaply.
3. **Revocation.** Should a binding be revocable (which keys must sign, and how does an anchor interact)? Deferred here.
4. **OTS discovery.** How clients find anchors efficiently (kind 1040 `#e` queries, NIP-65 outbox, or hosted OTS calendars).
5. **Name.** "PQAI" vs something descriptive; exact `kind` range conventions.
