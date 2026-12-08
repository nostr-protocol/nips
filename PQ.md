NIP-PQ
======

Post-Quantum Event Signatures
----------------------------

`draft` `optional`

This NIP extends the [NIP-01](./01.md) event signature format with ML-DSA, as specified in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), and SLH-DSA, as specified in [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). A signed `alg` tag selects the signature profile; its omission is permitted only for the legacy Schnorr and ML-DSA-44 profiles. This NIP defines post-quantum signatures, not encryption or key agreement. Support is optional and requires changes to both clients and relays.

## Motivation and scope

ML-DSA and SLH-DSA are designed to resist signature forgery by an adversary with a cryptographically relevant quantum computer. This proposal allows an event to be authenticated with a post-quantum signing key instead of a secp256k1 Schnorr key. It does not retroactively protect existing Schnorr signatures, establish the real-world identity of a public key, or encrypt event content.

ML-DSA is standardized in FIPS 204 with three parameter sets: ML-DSA-44, ML-DSA-65, and ML-DSA-87, targeting NIST security categories 2, 3, and 5 respectively. ML-DSA-44 has the smallest public keys and signatures. Larger parameter sets may be desirable for security margins or platform and hardware-key support.

SLH-DSA is a stateless hash-based signature scheme derived from SPHINCS+. FIPS 205 defines SHA2 and SHAKE families, each with 128s, 128f, 192s, 192f, 256s, and 256f parameter sets. The `s` variants prioritize smaller signatures and the `f` variants prioritize faster signing. Legacy SPHINCS+ encodings and prehash variants are not aliases for the pure SLH-DSA profiles defined here.

Implementations supporting this extension MUST support Schnorr and ML-DSA-44 and MAY support ML-DSA-65, ML-DSA-87, and any of the twelve SLH-DSA profiles below. Untagged events preserve the original length-based inference for Schnorr and ML-DSA-44. A signed `alg` tag explicitly selects a profile; it is a declaration, not a negotiation or permission to try alternative algorithms. Additional algorithms require a separately specified profile covering encoding, signing input, context, and validation, not merely a new name.

This is a protocol design choice, not a claim that industry has converged on ML-DSA-44 specifically or that it is optimal for every application.

## Event format

Events retain the NIP-01 fields, serialization, SHA-256 event ID calculation, and kind range of 0 through 65535. This proposal changes the permitted public-key and signature lengths:

| Signature scheme | `pubkey` bytes | `pubkey` hex characters | `sig` bytes | `sig` hex characters |
| --- | ---: | ---: | ---: | ---: |
| BIP-340 Schnorr (NIP-01) | 32 | 64 | 64 | 128 |
| ML-DSA-44 | 1312 | 2624 | 2420 | 4840 |
| ML-DSA-65 | 1952 | 3904 | 3309 | 6618 |
| ML-DSA-87 | 2592 | 5184 | 4627 | 9254 |
| SLH-DSA-SHA2-128s | 32 | 64 | 7856 | 15712 |
| SLH-DSA-SHA2-128f | 32 | 64 | 17088 | 34176 |
| SLH-DSA-SHA2-192s | 48 | 96 | 16224 | 32448 |
| SLH-DSA-SHA2-192f | 48 | 96 | 35664 | 71328 |
| SLH-DSA-SHA2-256s | 64 | 128 | 29792 | 59584 |
| SLH-DSA-SHA2-256f | 64 | 128 | 49856 | 99712 |
| SLH-DSA-SHAKE-128s | 32 | 64 | 7856 | 15712 |
| SLH-DSA-SHAKE-128f | 32 | 64 | 17088 | 34176 |
| SLH-DSA-SHAKE-192s | 48 | 96 | 16224 | 32448 |
| SLH-DSA-SHAKE-192f | 48 | 96 | 35664 | 71328 |
| SLH-DSA-SHAKE-256s | 64 | 128 | 29792 | 59584 |
| SLH-DSA-SHAKE-256f | 64 | 128 | 49856 | 99712 |

`id`, `pubkey`, and `sig` MUST be lowercase hexadecimal strings without prefixes or whitespace. `id` remains exactly 32 bytes (64 hex characters). ML-DSA and SLH-DSA public keys and signatures MUST use the raw encodings defined by FIPS 204 and FIPS 205 respectively, without DER, PEM, or other wrappers.

### Algorithm selection: declaration first, inference only when absent

Implementations MUST inspect the `alg` declaration before using public-key length to select a scheme. Key lengths are not unique algorithm identifiers: the SLH-DSA 128s and 128f profiles have 32-byte public keys, just like Schnorr.

When no tag has `alg` as its first element, implementations MUST infer the signature scheme solely from the exact length of `pubkey`:

- 64 hex characters (32 bytes): BIP-340 Schnorr.
- 2624 hex characters (1312 bytes): ML-DSA-44.
- Any other length: reject as unsupported.

When an `alg` tag is present, it MUST occur exactly once and contain exactly two string elements, for example:

```json
["alg", "ML-DSA-87"]
```

The case-sensitive identifiers defined here are `schnorr` (NIP-01 BIP-340), `ML-DSA-44`, `ML-DSA-65`, `ML-DSA-87`, and the twelve exact `SLH-DSA-...` names in the table, including their lowercase `s` or `f` suffix. Explicit `schnorr` and `ML-DSA-44` declarations are permitted. The declared profile MUST determine verification, and both public-key and signature lengths MUST match it. Implementations MUST reject unknown or locally unsupported profiles, malformed declarations, and duplicate `alg` tags, even identical duplicates. They MUST NOT fall back to key-length inference when a declaration exists. ML-DSA-65, ML-DSA-87, and every SLH-DSA profile require an explicit tag.

In particular, a 32-byte `pubkey` with `["alg", "SLH-DSA-SHA2-128f"]` MUST be verified as SLH-DSA-SHA2-128f, never as Schnorr. Without an `alg` tag, the same key length selects Schnorr only; an SLH-DSA-sized signature then fails Schnorr's signature-length check. Implementations MUST NOT try SLH-DSA after that failure.

| `alg` declaration | Public-key bytes | Selection |
| --- | ---: | --- |
| Absent | 32 | Schnorr; require a 64-byte signature and successful BIP-340 verification |
| Absent | 1312 | ML-DSA-44; require a 2420-byte signature and successful verification |
| Absent | Any other length | Reject |
| `SLH-DSA-SHA2-128f` | 32 | SLH-DSA-SHA2-128f; require a 17088-byte signature and successful verification |
| Any other supported declaration | Matching profile length | Use only the declared profile |
| Unknown, unsupported, malformed, duplicate, or length-mismatched declaration | Any | Reject; no fallback |

The selected profile MUST also determine whether an event is classical or post-quantum in subsequent processing. A witness, application, or storage adapter MUST NOT classify an event as classical solely because its public key is 32 bytes long.

The `alg` tag is part of the existing serialized `tags` array and is therefore covered by the event ID and signature. Adding, removing or changing it creates a different event that must be signed again. A top-level JSON `alg` property is not defined by this NIP and MUST NOT select the algorithm. Tag names remain case-sensitive; only the exact name `alg` is reserved here.

After selecting the scheme, implementations MUST check that `sig` has the corresponding length in the table above and reject a mismatch. Signature length is a validation check, not an algorithm selector. Public-key length alone does not establish that an event is valid; encoding, event ID, and signature verification are still required. A public key longer than 64 hex characters is not sufficient to identify ML-DSA-44.

The signature scheme MUST NOT be inferred from `kind`. Existing event kinds retain their meanings: for example, a kind 1 event remains a text note under any supported scheme. No new event kind or kind-number offset is introduced. A failed verification MUST NOT fall back to another algorithm.

The public key and signature together occupy 7,464 hex characters for ML-DSA-44, compared with 192 for Schnorr. This adds 7,272 bytes to a JSON event with otherwise identical fields. SLH-DSA signatures alone occupy 15,712 to 99,712 hex characters. Clients and relays need to account for this overhead and algorithm-specific costs in message limits, storage, signing and verification budgets.

## Signing

These steps apply to the post-quantum profiles; Schnorr signing remains as specified by NIP-01/BIP-340.

1. Set `pubkey` to the lowercase hexadecimal encoding of the selected post-quantum public key. For ML-DSA-65, ML-DSA-87, or any SLH-DSA profile, include exactly one matching `alg` tag. For ML-DSA-44, the tag is optional; preserve its absence when signing in the original untagged profile.
2. Serialize `[0, pubkey, created_at, kind, tags, content]` using the NIP-01 serialization rules.
3. Compute SHA-256 over the UTF-8 serialization. Set `id` to its lowercase hexadecimal encoding.
4. Sign the **32 raw digest bytes** with ordinary FIPS 204 ML-DSA or pure FIPS 205 SLH-DSA, according to the selected parameter set, using an **empty context string** (zero bytes).
5. Set `sig` to the lowercase hexadecimal encoding of the signature, with the exact length specified in the table.

The signed message is not the 64-character hexadecimal ID or the serialized JSON. Although the event is hashed to obtain its ID, these profiles use ordinary ML-DSA or pure SLH-DSA over that digest; they do not use the distinct HashML-DSA or HashSLH-DSA interfaces. The context is fixed by this profile, not chosen per application or event. In particular, `kind` is already committed by the event ID and MUST NOT be used as the context. Implementations SHOULD use randomized signing with a cryptographically secure random source.

## Verification

Before accepting an event, a supporting implementation MUST:

1. Validate the required fields and types under NIP-01, including integer timestamps and kinds, string content, and arrays of string tags. Validate the `alg` declaration if present; otherwise apply the two-scheme inference rule. Reject malformed hexadecimal encodings and check both key and signature lengths for the selected profile before invoking cryptography.
2. Reconstruct the NIP-01 serialization from the received event fields and compute its SHA-256 digest.
3. Check that the lowercase hexadecimal digest equals the received `id`. Reject any mismatch, even if a signature over the supplied `id` would verify.
4. For the selected `schnorr` profile, apply NIP-01/BIP-340 verification. For the selected ML-DSA or SLH-DSA profile, verify the signature over the recomputed 32-byte digest with that parameter set, the received public key, and an empty context string.
5. Accept only if verification succeeds and the event also satisfies the applicable relay or application policy.

An implementation lacking support for the selected algorithm MUST NOT accept the event as a valid signed event, even if its key length matches a supported algorithm. Verification authenticates the event against the given key; applications remain responsible for deciding whether that key is trusted or authorized.

## Untagged compatibility

Existing untagged Schnorr and ML-DSA-44 events retain their serialization, IDs and verification rules. Do not insert `alg` tags into stored events: doing so invalidates their signatures. Historical events that already used an `alg` tag for an unrelated purpose may be rejected by implementations adopting this reservation. Older clients that ignore tags do not enforce these algorithm-selection rules; their successful Schnorr verification alone is not conformance to this extension.

## Compatibility

Ordinary NIP-01 implementations expect Schnorr signatures and cannot validate post-quantum events unchanged, even when a post-quantum public key is 32 bytes long. Supporting relays need to preserve the full public key in storage and `authors` filters, and use it in replaceable-event and addressable-event identity comparisons. They MUST NOT truncate or hash the key into a 32-byte substitute. Event IDs and references using those IDs remain 32 bytes.

Within this extension, public-key references in `p` tags, the optional author field of `e` tags, and the public-key component of `a` tags use the full lowercase hexadecimal key. Supporting clients and relays must handle those longer values, including corresponding tag filters. Other NIPs that require a secp256k1 public key are not automatically extended by this proposal.

This NIP does not define ML-DSA or SLH-DSA encodings for [NIP-19](./19.md) `npub`, `nsec`, or public-key-bearing TLV entities. Existing key encodings MUST NOT be reused for post-quantum keys without a separate specification, even when their byte lengths match. It also does not define migration or a binding between an existing Schnorr identity and a new post-quantum identity. A binding authenticated only by Schnorr inherits that scheme's limitations.

## Example: social identity anchor (informative)

An application could use an ML-DSA-44-signed kind 0 metadata event as an anchor record for a social identity. The event retains kind 0's metadata meaning and JSON-encoded `content`. The event's tags could identify the Schnorr public keys authorized to sign everyday events on that identity's behalf, using an application-defined authorization tag. Tag values would contain the 64-character lowercase hexadecimal public keys; clients could display these keys to users as `npub`s. The profile metadata would remain in `content`.

An application-defined tag might look like:

```text
["delegation-signing", <p1>, <p2>, ...]
```

Here, each `p1`, `p2`, etc. represents a Schnorr public key encoded as 64 lowercase hexadecimal characters. The tag name and format are illustrative only; this NIP does not standardize them or assign them delegation semantics.

For example, an identity could maintain an ML-DSA-44 anchor key and authorize separate Schnorr keys for a mobile client and a desktop client. Both clients would continue publishing ordinary Schnorr-signed events under their own public keys and existing event kinds. An application that trusts the anchor key and understands the authorization convention could associate those events with the anchored identity. A later PQ-signed kind 0 metadata event could update the authorized keys while preserving the profile metadata.

This illustrates separating a long-lived identity key from everyday signing keys. The PQ signature authenticates the anchor record; events signed by the authorized Schnorr keys retain Schnorr's security properties. Standard clients do not automatically interpret such an association as delegation.

The PQ signature covers these tags as part of the event serialization. This NIP does not assign an authorization tag name or define a delegation protocol. A separate specification would need to define the tag format, scope and validity period of authorizations, updates and revocation, treatment of historical events, and how clients establish trust in the anchor key and obtain its current record. An ordinary `p` tag alone does not imply signing authority.

## Encryption is separate

ML-DSA and SLH-DSA keys are signing keys and cannot replace the secp256k1 ECDH keys used by [NIP-44](./44.md). NIP-44 version 2 is not post-quantum secure; changing an event signature does not change its encryption or key agreement. This proposal also does not make [NIP-59](./59.md) wrapping post-quantum secure or modify either NIP's required signature scheme.

A post-quantum encryption extension would need its own specification for key establishment, authenticated key distribution, key derivation, authenticated encryption, and recovery. ML-KEM is a separate primitive with separate keys; its presence in an implementation is not, by itself, such a protocol.

## Implementation experience (informative)

[Stroma](https://github.com/trbouma/stroma) provides an experimental `stroma.pq.PQBackend` with ML-DSA-44 key generation, signing, and verification, and separate ML-KEM-768 operations. Its primitive API accepts explicit context bytes. To implement this NIP, an event adapter would pass the recomputed 32-byte event digest and `context=b""`.

At the reviewed [Stroma revision](https://github.com/trbouma/stroma/tree/2571bb978d16868539efe2d8f5573650946ad01c), its standard `Event` class still signs and verifies Schnorr events. The PQ primitive backend is therefore implementation experience, not a complete built-in implementation of this event extension. Its proposed signed/encrypted envelope uses a different transcript and context (`stroma-pq-v1`); those signatures and fixtures are not test vectors for this NIP.

[PQRelay](https://github.com/trbouma/pqrelay/tree/81abc22011a6bc3612afd365b2cd2d93b129e74a) supplies an experimental event adapter and relay integration using Stroma for cryptography and Monstr for relay storage and subscriptions. Its `PQEvent` adapter signs the raw 32-byte event digest with ML-DSA-44 and an empty context, enforces exact key/signature sizes and lowercase hexadecimal encoding, and recomputes the event ID before verification. Its query adapter validates both classical and ML-DSA events. The repository includes optional native tests for signing, tamper rejection, and local SQLite-backed relay publishing and retrieval. It does not implement post-quantum encryption.

This implementation is experimental, not a conformance claim. Its included relay test queries by event ID and does not establish coverage of long-key author/tag filters or replaceable/addressable-event behavior. Those compatibility cases still need verification.

Interoperability testing for this NIP should include complete event vectors with canonical serialization, event ID, public key, and signature. Negative cases should cover changes to every signed field, a valid signature over an incorrect supplied ID, malformed encodings, incorrect length pairs, nonempty contexts, and signing the hexadecimal ID instead of its raw bytes. Such event-level vectors remain to be supplied; the abbreviated example from the initial draft is not a verification vector.

Selection tests should explicitly cover a tagged 32-byte SLH-DSA public key, rejection of the same signature shape without a tag, and rejection of a valid Schnorr signature accompanied by an unsupported or mismatched `alg` declaration. Include same-length SLH-DSA profiles with different hash families to confirm that implementations use the exact declaration rather than guessing from key or signature lengths. A 32-byte SLH-DSA event must also remain classified as post-quantum in downstream processing.
