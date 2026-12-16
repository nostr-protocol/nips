NIP-PQ
======

Post-Quantum Event Signatures
----------------------------

`draft` `optional`

This NIP extends the [NIP-01](./01.md) event signature format with ML-DSA, as specified in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final), and SLH-DSA, as specified in [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). Post-quantum events require a signed `alg` tag; 32-byte Schnorr events MUST NOT carry one. This NIP defines post-quantum signatures, not encryption or key agreement. Support is optional and requires changes to both clients and relays.

## Motivation and scope

ML-DSA and SLH-DSA are designed to resist signature forgery by an adversary with a cryptographically relevant quantum computer. This proposal allows an event to be authenticated with a post-quantum signing key instead of a secp256k1 Schnorr key. It does not retroactively protect existing Schnorr signatures, establish the real-world identity of a public key, or encrypt event content.

ML-DSA is standardized in FIPS 204 with three parameter sets: ML-DSA-44, ML-DSA-65, and ML-DSA-87, targeting NIST security categories 2, 3, and 5 respectively. ML-DSA-44 has the smallest public keys and signatures. Larger parameter sets may be desirable for security margins or platform and hardware-key support.

SLH-DSA is a stateless hash-based signature scheme derived from SPHINCS+. FIPS 205 defines SHA2 and SHAKE families, each with 128s, 128f, 192s, 192f, 256s, and 256f parameter sets. The `s` variants prioritize smaller signatures and the `f` variants prioritize faster signing. Legacy SPHINCS+ encodings and prehash variants are not aliases for the pure SLH-DSA profiles defined here.

Implementations supporting this extension MUST support Schnorr and ML-DSA-44 and MAY support ML-DSA-65, ML-DSA-87, and any of the twelve SLH-DSA profiles below. A signed `alg` tag explicitly selects a profile; it is a declaration, not a negotiation or permission to try alternative algorithms. Additional algorithms require a separately specified profile covering encoding, signing input, context, and validation, not merely a new name.

This is a protocol design choice, not a claim that industry has converged on ML-DSA-44 specifically or that it is optimal for every application.

## Event format

Events retain the NIP-01 fields, serialization, SHA-256 event ID calculation, and kind range of 0 through 65535. The 32-byte BIP-340 public key is a property of the NIP-01 Schnorr profile, not a common limit in this extension. The `pubkey` field carries the full verification key in the wire encoding below, not a hash of the key. The selected profile fixes the exact lengths of `pubkey` and `sig`:

| Signature scheme | `pubkey` bytes | `pubkey` hex characters | `sig` bytes | `sig` hex characters |
| --- | ---: | ---: | ---: | ---: |
| BIP-340 Schnorr (NIP-01) | 32 | 64 | 64 | 128 |
| ML-DSA-44 | 1312 | 2624 | 2420 | 4840 |
| ML-DSA-65 | 1952 | 3904 | 3309 | 6618 |
| ML-DSA-87 | 2592 | 5184 | 4627 | 9254 |
| SLH-DSA-SHA2-128s | 33 | 66 | 7856 | 15712 |
| SLH-DSA-SHA2-128f | 33 | 66 | 17088 | 34176 |
| SLH-DSA-SHA2-192s | 48 | 96 | 16224 | 32448 |
| SLH-DSA-SHA2-192f | 48 | 96 | 35664 | 71328 |
| SLH-DSA-SHA2-256s | 64 | 128 | 29792 | 59584 |
| SLH-DSA-SHA2-256f | 64 | 128 | 49856 | 99712 |
| SLH-DSA-SHAKE-128s | 33 | 66 | 7856 | 15712 |
| SLH-DSA-SHAKE-128f | 33 | 66 | 17088 | 34176 |
| SLH-DSA-SHAKE-192s | 48 | 96 | 16224 | 32448 |
| SLH-DSA-SHAKE-192f | 48 | 96 | 35664 | 71328 |
| SLH-DSA-SHAKE-256s | 64 | 128 | 29792 | 59584 |
| SLH-DSA-SHAKE-256f | 64 | 128 | 49856 | 99712 |

`id`, `pubkey`, and `sig` MUST be lowercase hexadecimal strings without whitespace or a textual `0x` prefix. `id` remains exactly 32 bytes (64 hex characters). Signatures and underlying verification keys use the raw encodings defined by their respective standards, without DER or PEM.

For all four SLH-DSA-128 profiles, `pubkey` MUST encode exactly 33 bytes: the reserved byte `0x00` followed by the 32-byte FIPS 205 public key. The first two hex characters are therefore `00`. The other SLH-DSA profiles and all ML-DSA profiles use their raw key bytes on the wire. The marker separates SLH-DSA-128 from the 32-byte Schnorr namespace; it does not select the exact SLH-DSA profile. The signed `alg` tag still does that. Implementations MUST preserve the marker in the event serialization, signed references, and author comparisons. Remove it only when obtaining the raw key for cryptographic verification.

### Algorithm selection: key length and signed declaration

Use the decoded wire length of `pubkey`, not the number of hex characters, to apply these rules. An `alg` tag is any tag whose first element is the exact string `alg`.

| Wire public key length | Required `alg` tag | Verification profile |
| --- | --- | --- |
| 32 bytes (64 hex characters) | MUST be absent | BIP-340 Schnorr only |
| 33 bytes (66 hex characters) | Exactly one SLH-DSA-128 profile | The declared SLH-DSA-128 profile; first key byte MUST be `00` |
| More than 33 bytes | Exactly one supported post-quantum profile | The declared profile, with its exact key and signature lengths |
| Fewer than 32 bytes | N/A | Invalid |

**A 32-byte wire `pubkey` with any `alg` tag is invalid**, even if the tag declares `schnorr`, is malformed, or the Schnorr signature would otherwise verify. A key longer than 32 bytes without an `alg` tag is invalid, including an ML-DSA-44 key.

For a post-quantum event the tag MUST occur exactly once and consist of exactly two strings, for example:

```json
["alg", "ML-DSA-44"]
```

Allowed declarations are the exact case-sensitive ML-DSA and SLH-DSA names in the table above. For example, `["alg", "SLH-DSA-SHA2-128f"]` requires a 33-byte wire key beginning with `00` and a 17,088-byte signature. A longer key does not authorize an arbitrary algorithm or length. Reject unknown, unsupported, malformed, duplicate, or mismatched declarations. Never fall back to another profile. The name `schnorr` is used internally for author comparisons; it is not a permitted `alg` declaration.

The selected profile MUST also determine whether an event is classical or post-quantum in subsequent processing. A witness, application, or storage adapter MUST NOT classify events by key length instead of the verified profile.

The `alg` tag is part of the existing serialized `tags` array and is therefore covered by the event ID and signature. Adding, removing or changing it creates a different event that must be signed again. A top-level JSON `alg` property is not defined by this NIP and MUST NOT select the algorithm. Tag names remain case-sensitive; only the exact name `alg` is reserved here.

After selecting the scheme, implementations MUST check that `sig` has the corresponding length in the table above and reject a mismatch. Signature length is a validation check, not an algorithm selector. Public-key length alone does not establish that an event is valid; encoding, event ID, and signature verification are still required. A public key longer than 64 hex characters is not sufficient to identify ML-DSA-44.

The signature scheme MUST NOT be inferred from `kind`. Existing event kinds retain their meanings: for example, a kind 1 event remains a text note under any supported scheme. No new event kind or kind-number offset is introduced. A failed verification MUST NOT fall back to another algorithm.

The public key and signature together occupy 7,464 hex characters for ML-DSA-44, compared with 192 for Schnorr. This adds 7,272 bytes to the two encoded fields, before counting the required `alg` tag. SLH-DSA signatures alone occupy 15,712 to 99,712 hex characters. Clients and relays need to account for this overhead and algorithm-specific costs in message limits, storage, signing and verification budgets.

## Signing

These steps apply to the post-quantum profiles; Schnorr signing remains as specified by NIP-01/BIP-340.

1. Set `pubkey` to the lowercase hexadecimal encoding of the selected post-quantum wire key, including the required `00` marker for SLH-DSA-128. Include exactly one matching `alg` tag for every post-quantum profile.
2. Serialize `[0, pubkey, created_at, kind, tags, content]` using the NIP-01 serialization rules.
3. Compute SHA-256 over the UTF-8 serialization. Set `id` to its lowercase hexadecimal encoding.
4. Sign the **32 raw digest bytes** with ordinary FIPS 204 ML-DSA or pure FIPS 205 SLH-DSA, according to the selected parameter set, using an **empty context string** (zero bytes).
5. Set `sig` to the lowercase hexadecimal encoding of the signature, with the exact length specified in the table.

The signed message is not the 64-character hexadecimal ID or the serialized JSON. Although the event is hashed to obtain its ID, these profiles use ordinary ML-DSA or pure SLH-DSA over that digest; they do not use the distinct HashML-DSA or HashSLH-DSA interfaces. The context is fixed by this profile, not chosen per application or event. In particular, `kind` is already committed by the event ID and MUST NOT be used as the context. Implementations SHOULD use randomized signing with a cryptographically secure random source.

## Verification

Before accepting an event, a supporting implementation MUST:

1. Validate the required fields and types under NIP-01, including integer timestamps and kinds, string content, and arrays of string tags. Apply the key-length and `alg` rules above before selecting the verification profile. Reject malformed hexadecimal encodings and check key and signature lengths and any required key marker for the selected profile before invoking cryptography.
2. Reconstruct the NIP-01 serialization from the received event fields and compute its SHA-256 digest.
3. Check that the lowercase hexadecimal digest equals the received `id`. Reject any mismatch, even if a signature over the supplied `id` would verify.
4. For the selected `schnorr` profile, apply NIP-01/BIP-340 verification. For the selected ML-DSA or SLH-DSA profile, verify the signature over the recomputed 32-byte digest with that parameter set, the raw public key, and an empty context string. For SLH-DSA-128 only, remove the validated marker from the decoded wire key at this step, after recomputing the ID from the unmodified event.
5. Accept only if verification succeeds and the event also satisfies the applicable relay or application policy.

An implementation lacking support for the selected algorithm MUST NOT accept the event as a valid signed event, even if its key length matches a supported algorithm. Verification authenticates the event against the given key; applications remain responsible for deciding whether that key is trusted or authorized.

## Compatibility with earlier events

Existing Schnorr events without an `alg` tag retain their serialization, IDs and verification rules. Earlier experimental untagged ML-DSA-44 events and Schnorr events bearing an `alg` tag are invalid under this revision. Conforming replacements must be newly signed without rewriting stored events. Earlier experimental SLH-DSA-128 events with a raw 32-byte `pubkey` are not valid under this revision. Implementations MUST NOT accept that encoding as an alias or rewrite the stored event. If republished in the new encoding, the event has a new ID and must be signed again. Do not insert `alg` tags into stored events: doing so invalidates their signatures. This reservation also makes historical 32-byte events using the exact `alg` tag for an unrelated purpose invalid under this extension; older NIP-01 implementations are not enforcing this extension's rules. Older clients that ignore tags do not enforce these algorithm-selection rules; their successful Schnorr verification alone is not conformance to this extension.

## Compatibility

Ordinary NIP-01 implementations expect Schnorr signatures and cannot validate post-quantum events unchanged, and MUST NOT be assumed to support the extended author references. Event IDs and references by event ID remain 32 bytes.

### Author namespace

An event's **author key** is the pair `(signature profile, complete wire public key)`. The profile is `schnorr` for an accepted 32-byte-key event and the declared identifier for an accepted post-quantum event. Equal public-key bytes under different profiles MUST NOT be treated as the same author. This is a protocol namespace, not a claim about who controls the key.

Signing the `alg` tag binds the profile to one event. It does not, by itself, prevent a different event under a different profile from affecting the same account if account state is indexed only by raw key bytes. An unprefixed 32-byte SLH-DSA key can also be a valid x-only Schnorr public key. The marker prevents equality with a classical wire key even if Schnorr can no longer be relied on, and the profile component separates SLH-DSA variants that share a wire encoding.

Supporting implementations MUST use the author key for author equality and storage lookups, including replaceable-event keys `(author key, kind)` and addressable-event keys `(author key, kind, d)`. Where a relay implements author-authorized deletion, it MUST compare the deletion event's verified author key with the target event's author key, including requests that name the target by event ID. The full public key MUST be preserved. An implementation MAY hash it for an internal lookup index only if it checks the complete author key for equality; it MUST NOT send or accept the digest as a substitute for the full key.

### Author references

An author reference has the following canonical wire form:

- For `schnorr`, the existing 64-character lowercase hexadecimal public key, with no prefix.
- For every post-quantum profile, `<profile>~<keyhex>`, where `<profile>` is the exact, case-sensitive profile identifier and `<keyhex>` is the complete lowercase hexadecimal wire key for that profile, including its marker where required. The reference contains exactly one `~`; neither component contains `:`.

Implementations MAY accept a bare 2,624-character lowercase hexadecimal key as an input compatibility alias for `ML-DSA-44` references emitted by early implementations. It MUST resolve only to `ML-DSA-44`, and new references MUST use the qualified form. This reference alias does not make untagged events valid. A bare 64-character key always references Schnorr and MUST NOT also match a post-quantum profile. No other bare key lengths are defined. Malformed or unknown references MUST NOT be reinterpreted as a different profile or as an unconstrained match.

Use these forms in `authors` filters, `p` tag values, the optional author field of `e` tags, and the author component of address references in `a` tags. The address form remains `<kind>:<author-reference>:<d>`; split at the first two colons so `d` is preserved verbatim. `authors`, `#p` and `#a` matching MUST respect the profile and full key, including normalization of any accepted ML-DSA-44 alias. `#e` still matches the event ID. Normalization is for matching only: do not rewrite signed tags or stored events. The top-level event `pubkey` is the lowercase hex wire key only; it MUST NOT contain the textual `<profile>~` qualifier.

Other NIPs that require a secp256k1 public key are not automatically extended by this proposal.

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

This implementation is experimental, not a conformance claim. Its included relay test queries by event ID and does not establish coverage of profile-qualified author/tag filters, replacement or deletion. Those compatibility cases still need verification.

Interoperability testing for this NIP should include complete event vectors with canonical serialization, event ID, public key, and signature. Negative cases should cover changes to every signed field, a valid signature over an incorrect supplied ID, malformed encodings, incorrect length pairs, nonempty contexts, and signing the hexadecimal ID instead of its raw bytes. Such event-level vectors remain to be supplied; the abbreviated example from the initial draft is not a verification vector.

Selection tests should accept a correctly signed and tagged SLH-DSA-128 event with a 33-byte marked key. Reject a missing or incorrect marker, an absent or incorrect profile tag, and a marked key declared as Schnorr. Confirm that inserting or removing the marker changes the event ID and that a legacy verifier does not accept the marked event. Include same-length SLH-DSA profiles with different hash families to confirm that implementations use the exact declaration rather than guessing from lengths. Confirm Schnorr verifies without `alg` and fails with any `alg` tag, even when the underlying Schnorr signature verifies. Reject untagged ML-DSA-44 and any longer key whose encoding or length does not match its declaration. Confirm SLH-DSA events remain classified as post-quantum downstream.

Relay conformance tests should publish and retrieve a long-key event by its qualified author reference, exercise `p` and `a` tag filters, and confirm that a later event from the same author can replace it where the ordinary kind rules allow. Test that a deletion by a different author profile is not authorized, including when the target is named by event ID. Include a namespace test using synthetic author-key tuples with equal marked wire keys but different SLH-DSA profiles, so the comparison can be tested without requiring a real cross-profile key pair. Confirm that bare Schnorr references never match SLH-DSA events.

## Design trade-offs (informative)

- **Full keys versus fixed-width references.** Full verification keys make each event independently verifiable from its fields and the declared profile. They are repeated in follow lists, filters, address references, and author tags. A fixed-width key commitment with the full key in a versioned signature witness avoids repeating long keys in references, but changes the meaning of `pubkey` and the encoding of `sig`. An internal compact index does not reduce wire sizes.
- **Profile encoding.** This draft keeps `sig` as raw signature bytes (hex on the wire) and binds the algorithm choice in the signed `alg` tag. A versioned witness is a different way to carry algorithm and version information. Requiring the declaration for every post-quantum event avoids a special case for ML-DSA-44.
- **Baseline and context.** ML-DSA-44 remains the baseline; ML-DSA-65 hardware availability is a reason to revisit the trade-off against larger keys and signatures. A Nostr-specific non-empty context would separate these signatures from other protocols using the same key and signing input. It would be a different signing profile, not an alternate verifier input for the existing empty-context profiles.
