NIP-XX
======

Post-Quantum Identity Attestation (PQAI)
----------------------------------------

`draft` `optional`

This NIP lets an existing Nostr account bind its `npub` to a post-quantum (PQ) public key. Both keys sign one regular event. An OpenTimestamps proof establishes that the signed event existed by a particular Bitcoin block.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119.

## Motivation

**We don't need to agree on the future of Nostr to preserve the ability to migrate to it.**

This is a precaution, not a claim that `secp256k1` is broken or ever will be. If it remains secure, no migration is necessary. Existing clients and relays need not change.

Most decisions can wait: which algorithm should sign everyday events, whether identities should support key rotation, even whether to upgrade NIP-01 or move to a new protocol. One decision cannot wait until after a break. Once anyone can sign for an `npub`, a fresh signature can no longer distinguish the original account holder from an impersonator. A holder who binds an independent PQ key and timestamps the signed binding **before** a break leaves evidence that a future verifier can use to establish continuity.

This NIP defines that historical evidence, not who controls an account today. It does not make the PQ key a new account identifier, authenticate past notes, or decide how follows, mutes or Web of Trust transfer. Migration policy, identity resolution, key rotation, revocation, recovery, everyday signatures and encryption are separate problems.

## Wire format

An attestation is a **regular** [NIP-01](01.md) event of kind `3941` (provisional). Unlike a replaceable profile or key advertisement, a newer event does not supersede it. Relays need not retain it forever.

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

- `pubkey` is the account's 32-byte x-only public key in lowercase hex, not the bech32 `npub` string. `created_at` is an integer Unix timestamp in `0 … 2⁵³ − 1`. `content` MUST be empty.
- `tags` MUST contain exactly the three arrays shown, in order, with exactly the indicated elements. The version and algorithm names are literal and MUST match exactly. Verifiers MUST reject extra, missing or reordered tags.
- `pq` carries the 64-byte public key and `pq_sig` the 29,792-byte signature. Both MUST use canonical padded RFC 4648 §4 base64 (88 and 39,724 characters respectively). Reject incorrect lengths and strings that do not re-encode identically.
- `id` and `sig` are the ordinary NIP-01 event id and BIP-340 signature, respectively 32 and 64 bytes in lowercase hex.

Version 1 uses only **SLH-DSA-SHA2-256s** (FIPS 205, pure mode). Its security rests on hash functions. The roughly 40 KB cost is paid for an attestation, not for every note.

## Framing

The PQ transcript and mnemonic derivation use length-prefixed byte strings. Literal strings are ASCII. `‖` is byte concatenation; `u32be` is a 4-byte big-endian integer.

```text
enc(x_1, …, x_n) = u32be(len(x_1)) ‖ x_1 ‖ … ‖ u32be(len(x_n)) ‖ x_n
```

## Key Derivation

The PQ private key MUST NOT be derived from the `nsec`, any BIP-32 child key, or information recoverable from the `nsec` alone. Otherwise a break of `secp256k1` would expose both keys. A verifier cannot check key generation from the public event.

For mnemonic backup, we recommend reusing the account's existing 24-word [NIP-06](06.md) mnemonic and passphrase in a trusted signer. BIP-32 and the HKDF below derive **sibling** keys from the same BIP-39 seed. One backup covers both, but a leaked mnemonic and passphrase expose both. If the user has only an `nsec`, lacks a compatible mnemonic, or wants separate custody, generate a fresh 24-word mnemonic for PQAI. The same mnemonic and passphrase produce the same PQ key across all NIP-06 account indices; use separate phrases to avoid publicly linking accounts.

Implementations MAY support mnemonic derivation. If they do, they MUST use the following procedure with `n = 32` and `alg = "slh-dsa-sha2-256s"`:

1. **Mnemonic.** A canonical BIP-39 English phrase: 24 words, lowercase, separated by single spaces, NFKD-normalized. Reject other lengths and invalid checksums. The optional BIP-39 passphrase is the same NFKD-normalized passphrase NIP-06 would use for that mnemonic (empty by default).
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
   (SK, PK) = SLH-DSA.KeyGen_internal(SK.seed, SK.prf, PK.seed)
   ```
   `pk` in the `pq` tag is the full public key `PK.seed ‖ PK.root` (`2n` bytes); the secret key is the FIPS 205 expanded secret key.

When no mnemonic is used, the 96-byte seed MUST come from a CSPRNG and be backed up in full.

### Test Vector

Mnemonic: `abandon` ×23 + `art` (24 words, empty passphrase). BIP-39 seed: `408b285c123836004f4b8842c89324c1f01382450c0d439af345ba7fc49acf705489c6fc77dbd4e3dc1dd8cc6bc9f043db8ada1e243c4a0eafb290d399480840`.

- `slh-dsa-sha2-256s` (`n = 32`):
  - `pq_seed`: `fa0e956ee1d18c744fb79455b50f6cb9bc7d1aa67bf7fe59362dc2b9b60a7bdff6dfc961a6e6f1b79f3c7995282eac6e34c7815f0a4103b9c3d3ec43a8636ec83eddb0a573d86c8e2d88ae835b2f75baa5b18c4c1db3a68c204b4e8c5711ded0`
  - `pq` pk: `3eddb0a573d86c8e2d88ae835b2f75baa5b18c4c1db3a68c204b4e8c5711ded09ec68b8b116f0f3f0d2797b1d41029fec1e3da230f867bf02abe449d2613591d`
  - base64 pk: `Pt2wpXPYbI4tiK6DWy91uqWxjEwds6aMIEtOjFcR3tCexouLEW8PPw0nl7HUECn+wePaIw+Ge/AqvkSdJhNZHQ==`
## Signing and verification

The PQ signature cannot sign the final event id because the id itself commits to the `pq_sig` tag. Instead, sign the event with just the first two tags:

```text
alg  = "slh-dsa-sha2-256s"
CTX  = "nostr-pq-attest-v1"
pk   = base64_decode(E.tags[1][2])
D    = SHA-256(serialize(E.pubkey, E.created_at, E.kind, E.tags[0:2], E.content))
M    = enc("nostr-pq-attest-v1/sig", alg, pk, D)
```

`serialize` is the [NIP-01](01.md) compact UTF-8 JSON serialization `[0,pubkey,created_at,kind,tags,content]`. `pk` and `D` are raw bytes.

1. Sign `M` with the PQ secret key using pure SLH-DSA with context `CTX`. Signers MUST use hedged signing with fresh randomness.
2. Append `["pq_sig", base64(signature)]`, then compute the NIP-01 `id` and sign it with the account key. This commits the classical signature to the PQ signature as well as both public keys.
3. Verifiers MUST check the [wire format](#wire-format), recompute the full NIP-01 `id`, verify `sig` under `pubkey`, reconstruct `M` and verify the decoded `pq_sig` under `pk` with context `CTX`. Only an event passing all checks is **valid**. Validity alone says nothing about when the event was signed.

## OpenTimestamps anchor

Publishers SHOULD immediately submit the following digest to OpenTimestamps and publish a [NIP-03](03.md) [v2 proof](https://github.com/nostr-protocol/nips/pull/2569) once confirmed. Anyone can publish the proof.

```text
digest = SHA-256(hex_decode(E.id) ‖ hex_decode(E.sig))
```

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

An event is **anchored** only if a valid `kind:1040` event references its exact id, carries `["v", "2"]`, and its `.ots` proof verifies from the exact digest above (96 input bytes, hashed once) to a confirmed block in the verifier's accepted Bitcoin chain. Verify the proof and both events as specified in NIP-03 v2. Pending calendar receipts do not count.

Verifiers MUST NOT accept a v1 proof of `id` alone. An impersonator could stamp an unsigned event naming a victim's `pubkey` today and add the classical signature after a break. Including `sig` prevents this.

## Finding the earliest evidence

Clients SHOULD query multiple relays for `{"kinds":[3941],"authors":["<hex pubkey>"]}` and then `{"kinds":[1040],"#e":["<event id>"]}` for the returned ids, including locally retained evidence in the comparison.

For each valid attestation `E`, define:

```text
H(E) = lowest confirmed Bitcoin block height among all valid anchors for E
```

- An unanchored event has no `H(E)` and MUST NOT be treated as evidence of a pre-break binding.
- The earliest known evidence for an account is the attestation or attestations with the **lowest `H(E)`**. Neither event's `created_at`, the order of discovery, nor Bitcoin header timestamps determine precedence. Recompute the result when new evidence arrives or the accepted Bitcoin chain changes.
- Repeated attestations for the same key are not conflicts. If valid attestations name different PQ keys, clients MUST flag the conflict and show which evidence is anchored. If different keys share the earliest height, report a tie; event ids cannot establish which came first. A later attestation does not rotate or revoke an earlier one.

**Earliest known does not mean trusted.** An anchor proves existence by a block, not that the account key was secure then or that no earlier binding exists. If an account never attested, an impersonator could publish its first anchored binding after a break. A future migration policy might require a block height before a trusted cutoff. This NIP sets no cutoff and does not authorize an identity transfer.

## Preservation and privacy

Publishers SHOULD replicate both events across independent relays. Clients SHOULD retain the exact signed attestation and confirmed proof locally and support exporting and importing both events together for offline storage. The exact classical signature matters because it is not part of the NIP-01 id. Clients MUST NOT interpret disappearance from relays as revocation and MUST warn if new evidence conflicts with a previously trusted binding.

The binding publicly links the keys and may persist indefinitely. Back up the PQ secret independently of the public evidence: the proof cannot restore a lost secret.

## Signing test vector

Use the [mnemonic vector](#test-vector), NIP-06 account `0`, and the example event above (`created_at = 1796292000`). For this test only, set both FIPS 205 `addrnd` and BIP-340 auxiliary randomness to 32 zero bytes. Values below are hex; `pq_sig_hash` is SHA-256 of the raw PQ signature and `ots` is the starting digest, not a confirmed proof.

```json
{
  "pubkey": "1ca7e48a33d62063f25d79f18617cc892ef064628aaf80af485e41849343ca52",
  "D": "93064116aff60c5bce297ace1327560fdfd29b939575df1aa322d88fd6558c6c",
  "M": "000000166e6f7374722d70712d6174746573742d76312f73696700000011736c682d6473612d736861322d32353673000000403eddb0a573d86c8e2d88ae835b2f75baa5b18c4c1db3a68c204b4e8c5711ded09ec68b8b116f0f3f0d2797b1d41029fec1e3da230f867bf02abe449d2613591d0000002093064116aff60c5bce297ace1327560fdfd29b939575df1aa322d88fd6558c6c",
  "pq_sig_hash": "d76958d4091467fbbf4f594b2742979fd1231d135bcb2287a377f7a39b66021c",
  "id": "1f78156bae44ac2e68b1e99d3394d0ba535d16478b95150d0b75a9eb4dd25f4b",
  "sig": "60e9f4f97987575628bbb71a9524937d6392b0cf94cb6fb8be8e3c5e3152ff45a842732e625ea9c3b862760cf7b65866a9be2667bb9c699cf7985355236b2b6a",
  "ots": "1cca79f3cde649aad00a15bf1379dd3ad5f06cfdc026b2be0dac1497587a4bd6"
}
```

Negative cases: changing `created_at` and re-signing only the outer event MUST fail PQ verification. An extra tag MUST fail the wire format even with valid signatures. A proof starting at `id` instead of `ots` MUST NOT establish an anchor.

## Relationship to existing work

- [#2434](https://github.com/nostr-protocol/nips/pull/2434) separates mnemonic derivation from the `nsec`. PQAI keeps that separation but uses a regular event rather than a replaceable key advertisement so earlier evidence can remain addressable.
- [#2424](https://github.com/nostr-protocol/nips/pull/2424) uses mutual declarations to link accounts. Here both keys consent in one event without asking clients to merge identities.
- [#2566](https://github.com/nostr-protocol/nips/pull/2566) combines PQ identity, rotation, revocation and hybrid encryption. PQAI borrows its signing conventions without requiring clients to resolve current key state.
- [#2567](https://github.com/nostr-protocol/nips/pull/2567) also timestamps a signed migration link, but specifies a replacement protocol and a cutoff. Historical evidence can be collected before either decision is made.
- [#2185](https://github.com/nostr-protocol/nips/pull/2185) and [#2575](https://github.com/nostr-protocol/nips/pull/2575) address PQ event signatures. Authenticating future notes and protecting encrypted messages ([#1971](https://github.com/nostr-protocol/nips/issues/1971)) are separate from linking existing accounts to PQ keys.
