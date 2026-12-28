NIP-XX
======

TreasureFace Storage Claims, Attestations, and Parity Sidecars
--------------------------------------------------------------

`draft` `optional`

This NIP defines three Nostr event kinds for verifiable, direct, quarterly-arrears storage coordination over content-addressed BEP-52 hybrid archives (such as open-weight AI model archives), together with conventions for existing NIP-32 and NIP-51 kinds:

- `kind:32030` — addressable witnessed parity sidecar for a BEP-52 hybrid archive.
- `kind:32031` — addressable operator-signed storage `CLAIM` offer.
- `kind:2032` — regular, immutable 40-challenge possession probe `ATTESTATION` transcript.
- `kind:1985` — existing NIP-32 labels used as per-operator local storage policy.
- `kind:30004` — existing NIP-51 curation sets used as attributed third-party lenses.

All events use the canonical NIP-01 envelope signed with BIP-340 Schnorr over the event `id`. The sole trust root for an archive is its BEP-52 v2 infohash (`btmh`, `1220` + 64 lowercase hex characters); clients verify events locally without relying on a pooled balance, custodian, protocol fee, or global exclusion list.

Reference Rust implementation, Draft 2020-12 JSON schemas, and pinned test vectors: https://github.com/TreasureFace/treasure-face

## Event Kind Allocation

| Kind | Range | Type | Use |
|---:|---|---|---|
| `32030` | `30000 <= n < 40000` | addressable | Witnessed parity sidecar (`d = <btmh>:<witness_pubkey>`) |
| `32031` | `30000 <= n < 40000` | addressable | Storage `CLAIM` offer (`d = <btmh>:<superblock_index>:<shard_index>`) |
| `2032` | `1000 <= n < 10000` | regular | Immutable 40-challenge probe `ATTESTATION` transcript |

`kind:32030` and `kind:32031` are addressable events replaceable per `(kind, pubkey, d)`. `kind:2032` is a regular event and MUST NOT be treated as replaceable: quarterly arrears settlement requires the full 90-day history of round transcripts to remain auditable.

`kind:2003` (NIP-35 torrents) and `kind:30001` (deprecated NIP-51 pin lists) are distinct vocabularies and MUST NOT be repurposed.

## `kind:32030` — Witnessed Parity Sidecar

`kind:32030` is an addressable event published by a witness for a BEP-52 hybrid archive. It carries the parity commitment required to verify parity-piece possession proofs identically to systematic piece proofs. It lives strictly outside the torrent `info` dictionary and never modifies `btmh`/`btih` identity.

### Tags

Exactly four tags are required:

- `["d", "<btmh>:<witness_pubkey>"]` — addressable identifier (`btmh` + 64-hex witness pubkey).
- `["archive", "<btmh>"]` — canonical BEP-52 `1220` + 64 lowercase hex archive hash.
- `["witness", "<witness_pubkey>"]` — 64 lowercase hex x-only pubkey of the witnessing operator.
- `["t", "parity-sidecar"]` — event type marker.

The event `pubkey`, the `witness` tag, and the second component of `d` MUST be equal. The `archive` tag, the first component of `d`, and `content.btmh` MUST be equal.

### Content

`content` is a JSON-encoded object with `schema: "treasureface.parity-sidecar.v1"`:

- `btmh`: canonical BEP-52 archive hash (`1220` + 64 lowercase hex).
- `parity_matrix`: object `{field: "GF(2^8)", primitive_polynomial: "0x11d", form: "block-transposed Cauchy (M14′)", k, m, cell_bytes_by_L}` where `cell_bytes_by_L` maps admissible power-of-two piece lengths `L` (`256 KiB <= L <= 256 MiB`) to `cell_bytes = 16384 / (L / 16384)`.
- `parity_piece_layers`: `{entries, piece_length}` describing BEP-52 tree layering for parity pieces at admissible `L`.
- `parity_roots`: ordered array of `m` lowercase 64-hex BEP-52 Merkle roots (one per parity row in stored order).
- `piece_layout`: `"per-file piece-aligned sequence (D45); final partial piece of each file zero-padded to L before RS encode"`.
- `blob_hashes` *(optional)*: array of lowercase 64-hex flat `SHA-256(raw_bytes)` digests for serving pieces over Blossom (`NIP-B7` / `BUD-01` `GET /<sha256>`). Flat blob digests are strictly separate from BEP-52 Merkle `piece_layers`/`parity_roots`; clients downloading via Blossom MUST verify both the flat SHA-256 digest and the committed BEP-52 Merkle tree or parity root.

Clients MUST reject sidecars whose matrix geometry or roots disagree with the authenticated archive manifest.

## `kind:32031` — Storage `CLAIM` Offer

`kind:32031` is an addressable operator-signed offer to store a shard of an archive. It is an offer only, not custody. Settlement clients MUST derive payout destinations solely from signature-verified `CLAIM` events and MUST NOT accept raw unauthenticated payout addresses.

### Tags

Exactly ten tags are required:

- `["d", "<btmh>:<superblock_index>:<shard_index>"]` — addressable identifier.
- `["archive", "<btmh>"]` — canonical BEP-52 archive hash.
- `["superblock", "<uint>"]` — decimal superblock index (`0`-based).
- `["shard", "<uint>"]` — decimal shard index within the superblock.
- `["piece_range", "<start>-<end>"]` — inclusive decimal piece range (`start <= end`).
- `["commitment_root", "<64-hex>"]` — lowercase 64-hex Merkle commitment root for the claimed range.
- `["payout", "<rail-address>"]` — direct Monero subaddress (`monero:...`) or direct BOLT12 offer (`lno1...` / `lightning:lno1...`). Custodial or mint payout rails are rejected.
- `["rate_accepted", "<positive-decimal>"]` — positive decimal USD per decimal TB-month (up to 6 fractional digits, integer micro-USD).
- `["funded_through_round", "<uint>"]` — operator-signed funding assertion (advisory visibility only; not proof of funding).
- `["t", "claim"]` — event type marker.

The components of `d` MUST match `archive`, `superblock`, and `shard`. `content` MUST be the empty string `""`.

## `kind:2032` — Probe `ATTESTATION` Transcript

`kind:2032` is a regular, immutable NIP-01 event carrying one deterministic 40-challenge possession probe transcript seeded from public `drand` Quicknet randomness.

### Tags

Exactly six tags are required:

- `["d", "<btmh>:<shard_index>:<round>"]` — transcript locator tag agreeing with `content`.
- `["archive", "<btmh>"]` — canonical BEP-52 archive hash.
- `["shard", "<uint>"]` — decimal shard index.
- `["round", "<uint>"]` — decimal probe round number.
- `["drand_round", "<uint>"]` — public `drand` Quicknet round number.
- `["t", "attestation"]` — event type marker.

### Content

`content` is a JSON-encoded object with `schema: "treasureface.attestation-transcript.v1"`:

- `archive_btmh`, `shard_index`, `round`, `drand_round`: MUST match the corresponding tags.
- `seed_sha256_hex`: lowercase 64-hex `SHA-256(drand_signature)`.
- `operator_signature`: lowercase 128-hex operator transcript signature field (outer NIP-01 BIP-340 verification is mandatory).
- `challenge_count`: integer `40`.
- `challenges`: array of exactly 40 objects `{index, kind, piece, block, passed, response_time_ms}` where `index` covers `0..39` once each, `kind` is `"sweep"` or `"spot"`, `piece` and `block` are non-negative integers, `passed` is boolean, and `response_time_ms` is in `1..=5000`.
- `passed_challenges`: integer count of `passed == true` entries.
- `round_passed`: boolean, `true` **only** when `passed_challenges == 40` (binary 40/40 round pass).

Clients MUST reject transcripts whose challenge count, indices, `passed_challenges`, `round_passed`, or tag/content fields disagree.

## Conventions for Existing Kinds (`kind:1985`, `kind:30004`)

- **`kind:1985` (NIP-32 per-operator policy):** Scoped strictly to the signing operator's `pubkey` with empty `content` and three tags: `["L", "treasureface.operator-policy"]`, `["l", "store"|"skip"|"review", "treasureface.operator-policy"]`, and `["btmh", "<btmh>"]`. Clients filter locally and MUST NOT interpret any `kind:1985` event as a global exclusion list or admin override.
- **`kind:30004` (NIP-51 attributed curation sets):** Used as optional, visibly attributed third-party curation lenses. Default index ordering remains `btmh`-ascending with no editorial priority or popularity signal.

## Security Considerations

- Verify canonical NIP-01 `id` and BIP-340 `sig` before trusting any tag or content field, especially `payout`, `parity_roots`, and attestation results.
- Enforce exact tag/content agreement and reject malformed hex, non-canonical decimal integers, and unsupported payout rail prefixes.
- Retain all `kind:2032` events for the full arrears window; never overwrite prior rounds.
- No event kind defined here authorizes administrator overrides, protocol fees, pooled balances, or global exclusion lists.
