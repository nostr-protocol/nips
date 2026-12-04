NIP-PQ
======

Tabula Rasa
-----------

`draft` `optional`

This NIP is a counter-proposal to NIP-XX ([#2566](https://github.com/nostr-protocol/nips/pull/2566)) and is stacked on top of it. It assumes we fork. A binary protocol runs beside the current JSON protocol for a fixed overlap period. After a fixed cutoff date, the JSON protocol and every event signed with secp256k1 alone are dropped. Nothing in this design puts post-quantum data into JSON events, because many relay operators won't upgrade anyways, so anything we would be doing is useless for most of nostr.

Byte layouts are concrete so they can be criticized. Registry numbers are placeholders until assigned.

"Legacy" means the current JSON protocol (NIP-01 and everything built on it). MUST, SHOULD and MAY are used as in RFC 2119.

## Why a clean break

NIP-XX avoids a flag day by keeping the secp256k1 signature authoritative on legacy relays and adding post-quantum data next to it. That doesn't remove the flag day. It moves the flag day to Phase 3 and leaves it without a date.

1. Legacy relays decide what gets stored, replaced and deleted. NIP-XX's own table lists relay overwrite and delete DoS as classical through Phase 2. Once secp256k1 breaks, anyone can replace a user's kind 0, 3 and 10002 events, or the key-state event itself, on every relay that hasn't upgraded. They can also delete the user's events with kind 5. Upgraded clients can refuse the forgeries, but they read from the same relays, so the real data is already gone.
2. The npub binding only protects clients that pinned it before the break. The key-state event in Phases 1 and 2 is published under the npub and signed with secp256k1. A client that first sees the account after the break can't tell the real binding from a forged one.
3. Phase 3 needs relay changes anyway. Every relay that should stay safe after the break has to verify ML-DSA signatures, store key states and enforce `seq`. Operators have to deploy new code in either design. The only choice is whether that code speaks a new protocol or a set of exceptions on the old one.
4. Extending legacy events doesn't work in practice. Many legacy relays reject events whose JSON contains keys they don't know. Tags avoid that, but tags then carry 3.2 KB base64 signatures and 12 KB attestations, and the [measurements linked in the #2566 thread](https://github.com/nostr-protocol/nips/pull/2566#issuecomment-7374176452) show one of four test relays already rejecting the 12.2 KB kind 10203 event on size.
5. A soft migration has no end. While a secp256k1 signature counts on its own anywhere, legacy clients accept forgeries, and nobody can say when it's safe to stop accepting them. A cutoff date fixed in advance is the only point where the old signatures stop counting.
6. Every implementation changes anyway. Keys, signatures, identities and encryption all change, so every client, signer and relay ships new code. Once compatibility is gone, keeping the old format's problems buys nothing: JSON canonicalization for ids, hex everywhere, untyped tags, relay hints signed into events, and follow lists that two devices overwrite.

The cost: for the overlap period, clients publish everything twice, and accounts that don't link before the cutoff lose their history. Section 9 describes both.

## 1. Differences from NIP-XX

- Hard fork with a dual-protocol overlap and a cutoff, instead of three phases on unmodified relays.
- Binary encoding everywhere. No hex, no base64, no JSON.
- The identity is a hash of an inception record with a threshold of root keys and a mandatory pre-rotation commitment, not a hash of one root key.
- Every key is hybrid: at least one classical and at least one post-quantum algorithm, and every one of them signs.
- Hot keys expire after at most one year. That bounds how long a stale key state stays usable for a client that has never seen the account.
- The key state carries no KEM keys. Devices publish their own KEM keys, signed by their hot key, so the cold root isn't needed every time a prekey rotates.
- Tags are replaced by typed sections: directives for relays, typed references for indexing, schema-defined fields for applications, and segmented content.
- Lists (follows, mutes, bookmarks) become one record per entry, so two devices editing at the same time don't overwrite each other.
- No relay login. Every event is signed, so relays check `author` to control writes. Reads need no identity, and private content is protected by encryption, not by a relay deciding who may read. A signed login would hand the relay proof that links an identity to a network address and to everything it reads.

## 2. Conventions

### 2.1 Domain separation

Every hash, KDF and signature uses a label of the form `nostr/<purpose>`.

```text
H(label, data) = SHA-256(len(label) ‖ label ‖ data)     // len is one byte, label is ASCII
```

The length byte keeps labels prefix-free, so `nostr/key` and `nostr/keys` can't collide.

Post-quantum signatures use the context string parameter of FIPS 204 and FIPS 205 (up to 255 bytes) for the label. Classical algorithms have no context parameter, so they sign `H(label, digest)` instead. The digest is always 32 bytes.

| Label | Used for |
|---|---|
| `nostr/id` | identity hash of the inception record |
| `nostr/next` | pre-rotation commitment |
| `nostr/state` | key state id, and context for root signatures |
| `nostr/key` | hot key id |
| `nostr/retired` | hash of a retired-key list |
| `nostr/event` | event id, and context for event signatures |
| `nostr/relay` | hash of a relay URL in the `relays` directive |
| `nostr/mailbox` | MLS exporter label for mailbox tags |
| `nostr/link` | legacy link digest |
| `nostr/entry` | `d` value of a list entry |
| `nostr/seed/root`, `nostr/seed/next`, `nostr/seed/hot` | key derivation from a seed |

### 2.2 Encoding primitives

| Type | Encoding |
|---|---|
| `u8` | one byte |
| `u64` | 8 bytes, big-endian |
| `uvar` | unsigned LEB128, minimal, at most 10 bytes, value below 2^64 |
| `u8[N]` | exactly N raw bytes, with no length prefix, for example `u8[32]` |
| `bytes` | `uvar` length, then the bytes |
| `utf8` | `bytes` holding valid UTF-8 |
| `list<T>` | `uvar` count, then the items |

A decoder MUST reject any input that its encoder would not produce byte for byte: non-minimal `uvar`, trailing bytes, invalid UTF-8, unsorted or duplicated entries where order is defined, and unknown values in closed enums. Every value therefore has exactly one encoding, and nothing is ever re-serialized before hashing.

### 2.3 Algorithms

| Id | Algorithm | Family | Role | Public key | Signature or ciphertext |
|---|---|---|---|---|---|
| 1 | ML-DSA-44 (FIPS 204) | post-quantum | hot | 1,312 B | 2,420 B |
| 2 | ML-DSA-87 (FIPS 204) | post-quantum | root | 2,592 B | 4,627 B |
| 3 | SLH-DSA-SHA2-128s (FIPS 205) | post-quantum | root | 32 B | 7,856 B |
| 4 | FN-DSA-512 (FIPS 206) | post-quantum | hot, reserved until FIPS 206 is final | 897 B | up to 666 B |
| 5 | BIP-340 Schnorr on secp256k1 | classical | hot, root | 32 B | 64 B |
| 6 | Ed25519 (RFC 8032) | classical | hot, root | 32 B | 64 B |
| 7 | ECDSA on P-256 with SHA-256 (FIPS 186-5) | classical | hot, root | 33 B | 64 B |
| 16 | X-Wing (ML-KEM-768 + X25519) | hybrid | KEM | 1,216 B | 1,120 B |

Every signing key, root or hot, is hybrid, and a signature is valid only if every component verifies. A forger has to break both families. The classical half protects against a break of the post-quantum schemes, which are much younger, and the post-quantum half protects against Shor's algorithm. The classical half adds 64 bytes per signature.

```text
Component = alg u8 ‖ pk bytes
Key       = list<Component>      // sorted by alg, no duplicates
Sig       = list<bytes>          // one signature per component, in the same order
```

- A Key MUST contain at least one classical and at least one post-quantum component, and every component MUST use an algorithm registered for the key's role. More than two components are allowed, for example SLH-DSA, ML-DSA-87 and Ed25519 in one root key.
- Every component signs the same digest with the same label (section 2.1).
- A key can't be split. `key_id` and the inception record commit to the whole Key, so the signature of one component alone matches no key.
- Ed25519 signatures are verified under the ZIP-215 rules, and ECDSA signatures MUST have a low S value. Otherwise two relays could disagree about the same signature.
- The KEM is hybrid too. X-Wing holds as long as either ML-KEM-768 or X25519 does.

The recommended root key is SLH-DSA-SHA2-128s with a classical component. SLH-DSA depends only on hash functions, a different assumption from the lattice-based hot keys. If ML-DSA breaks, the roots can still revoke every hot key and move to another algorithm. The classical component can live on a hardware token, since most tokens sign with Ed25519 or P-256 but not with SLH-DSA. The recommended hot key is BIP-340 with ML-DSA-44.

Performance doesn't drive any of these choices. A hybrid key runs both algorithms. With liboqs and libsecp256k1, ML-DSA-44 signs in 34.3 µs and verifies in 11.6 µs, against 11.2 µs and 21.3 µs for BIP-340, so a BIP-340 + ML-DSA-44 signature takes about 46 µs to make and 33 µs to check.

### 2.4 Registries

Kinds, classes, algorithms, relations, target types, segment types, global field numbers, directives, frame types and reason codes all live in one registry file in the spec repository. A number is assigned when its NIP merges. Numbers are never reused. There is no experimental range on the public network; experiments run on private relays.

Relays need a registry update only to accept a new directive type (section 4.4) or a new signature algorithm. Relays and clients MUST implement every registered signature algorithm that isn't reserved, so the algorithms a user picks never limit which relays accept their events. Unknown kinds, relations, target types and fields need no relay update (sections 4.5 and 5).

## 3. Identity

### 3.1 Root sets and inception

```text
RootSet       = threshold u8 ‖ keys list<Key>
Establishment = roots RootSet ‖ next u8[32]

next = H("nostr/next", encoding of the next RootSet)
nid  = H("nostr/id", encoding of Establishment[0])
```

- `Establishment[0]` is the inception record. The 32-byte `nid` is the permanent identity. It appears as `author` in every event and as the target of every reference to the account.
- `threshold` MUST be between 1 and the number of keys. Every key MUST be a hybrid key valid for the root role (section 2.3).
- `next` is required. The next root set stays offline and unpublished until it is used. Someone who steals the current roots can't rotate them, because they don't know the next set.
- A rotation appends `Establishment[i]`. It is valid only if `H("nostr/next", Establishment[i].roots) == Establishment[i-1].next`.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/4e2a8ce355318328d8ff950800aa82a36b164f3218b16ca15d82a3a419b6593e.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/c50f37136573e48e793af6ff25ba48290ed7ad73a9d133340b81a2c3dc6de16c.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/d5127cfc56037700af27dca662f9c52d698e23bdfed05e074d215639dbcfb8db.svg">
  <img alt="The pre-rotation chain. The inception record holds root set R0 and next, the hash of R1; the nid is the hash of the inception record. Rotation 1 reveals R1, which must hash to the inception record's next value, and commits to H(R2). R2 stays offline and unpublished until the next rotation. A thief holding R0 can sign states but can't add rotation 1 without R1." src="https://cherry.cyberguy.fyi/70d1c72b8d54c41ba57ec2b6ed3c06c12af7f6e2de7cefbe503249d5a4c9e07f.svg">
</picture>

A 2-of-3 root set (hardware key, paper backup, social recovery) is the recommended setup. A single root with threshold 1 is allowed.

### 3.2 Seeds

- Every seed is 32 bytes from a CSPRNG. No key is ever derived from a legacy `nsec` or from a legacy NIP-06 mnemonic. The link record in section 9 proves continuity with the old key instead.
- Each key component is derived with HKDF-SHA256 from the seed, with `info` set to the label followed by the component's `alg` byte, expanded to the seed length the algorithm's key generation takes.
- The next root set SHOULD come from a separate seed, stored separately. If both sets come from one seed, pre-rotation protects against a leaked root key but not against a leaked seed.
- Hot keys are generated on the device that uses them. Their secret keys never leave that device.

Bech32 display forms: `nid1…` for an identity and `nseed1…` for a seed.

### 3.3 Key state

```text
HotKey       = key Key ‖ not_after u64 ‖ kinds list<uvar>
RetiredKey   = HotKey ‖ retired_at u64
RetiredKeys  = list<RetiredKey>

StateBody =
  nid             u8[32]
  establishments  list<Establishment>   // [0] is inception, then every rotation in order
  seq             uvar
  prev            u8[32]                // state id of the previous state; zeros when seq = 0
  created_at      u64                   // milliseconds since the Unix epoch
  hot             list<HotKey>
  compromised     list<u8[8]>           // key ids
  retired         list<u8[32]>          // hashes of RetiredKeys lists

RootSig     = index u8 ‖ sig Sig        // index into the current root set
SignedState = StateBody ‖ list<RootSig>

state_id = H("nostr/state", StateBody)
key_id   = first 8 bytes of H("nostr/key", encoding of the Key)
```

- The current root set is the root set of the last establishment. At least `threshold` distinct roots sign `state_id` with context `nostr/state`. Signatures are sorted by `index`.
- `not_after` MUST NOT be later than `created_at` plus 366 days. The cold roots therefore sign at least once a year.
- `kinds` restricts what the hot key may sign. An empty list means any kind. A browser session can get a key that only posts notes and reactions.
- A key is retired by moving it from `hot` into a retired-key list. Retired-key lists are content-addressed records that relays serve by hash. The state keeps only their 32-byte hashes, so it doesn't grow with every old device. A client fetches a retired-key list only when it meets a `key_id` that isn't in `hot`.
- A key is marked compromised by adding its `key_id` to `compromised`. That list is never pruned.

### 3.4 Validating a key state

A client or relay MUST check, in order:

1. `H("nostr/id", establishments[0]) == nid`.
2. Every rotation matches the `next` commitment before it.
3. Every root key and hot key is a hybrid key valid for its role (section 2.3).
4. The signatures meet the threshold of the current root set.
5. Every hot key respects the `not_after` limit and has a unique `key_id`.

States are ordered by the pair `(number of establishments, seq)`. A state with a lower pair than the cached one is ignored. Ordering on establishments first means a thief holding an old root set can't override a rotation by publishing a higher `seq`. `prev` gives each state a hash link to its predecessor for audits. Gaps are allowed, because a client may miss states.

Two validly signed states with the same pair and different `state_id` prove that the roots signed conflicting states. Relays keep and serve both, and clients mark the identity as compromised.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/431a30292ad297c40b2e4051eff8c69d224dfc43c45112230564e4927672f536.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/f66600081e876c5745d58e2e630be043440f951bcafa0cd0d2b5e296a25efadd.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/101267fb9d38228cf36db99378323c5d3f96c38b51c6546105757bb9d6f124ed.svg">
  <img alt="Which key state a client keeps, by rotation count and seq compared with the cached state. Fewer rotations: ignored. Same rotations with a lower seq: ignored. Same rotations and the same seq with a different state_id: a fork proof. Same rotations with a higher seq: replaces the cached state. More rotations: replaces the cached state whatever the seq, highlighted." src="https://cherry.cyberguy.fyi/c3b2301bbf744eb3768d9e30f780620c85ee0447dd42c83188b272ec555b719a.svg">
</picture>

### 3.5 Revocation

- Retired: events signed by the key stay valid if `created_at` is at or before both `retired_at` and `not_after`. A thief who holds a retired key can still sign backdated events. If theft is possible, use compromised instead.
- Compromised: every event signed by the key is invalid, whatever its `created_at` says. Relays delete those events. The owner may sign again, under a current key, any event they want to keep.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/c14f2bcb83739466a98cd7587803d6fcd2ddc1ac846b83ab057afbc143224c7c.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/7efc34849d56c12a044feee09dfcccb631764bb6302240662954943767f9aa14.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/cb4bf963b39f79ca23ed1ee898af90efadb908de032928730d7c4e6a51392889.svg">
  <img alt="Event validity for a retired key and a compromised key along a timeline marked added, retired_at and not_after. Retired: events dated before retired_at pass and events dated after it fail, but an event signed after retired_at and dated before it still passes; a dashed arrow runs from where it was signed to the date it claims. Compromised: every event signed by the key fails, whatever its date." src="https://cherry.cyberguy.fyi/ca19d31b178d291f22a9412de758ae3532f70d7649c753b5eee92e3c1cc17704.svg">
</picture>

`created_at` is chosen by the author, so "invalid after time X" can't be enforced. The two modes above are the only ones the protocol can enforce.

### 3.6 Clients that have never seen the account

A relay can serve an old state to a client seeing the account for the first time. Mandatory expiry limits how long such a state stays usable. Clients SHOULD fetch the state from several relays and keep the highest valid one.

## 4. Events

### 4.1 Body

```text
EventBody =
  version       u8          // 1
  class         u8          // 0 regular, 1 replaceable, 2 addressable, 3 ephemeral
  kind          uvar
  author        u8[32]      // nid
  created_at    u64         // milliseconds since the Unix epoch
  d             bytes       // present only when class = 2
  directives    list<Directive>
  refs          list<Ref>
  fields        list<Field>
  private       bytes       // empty when absent
  content_type  u8          // 0 none, 1 segments, 2 markdown, 3 opaque
  content                   // absent | list<Segment> | utf8 | bytes

id = H("nostr/event", EventBody)
```

The first six fields, `version` through `d`, are the header.

The id is never sent. Receivers compute it from the body, which removes the "id doesn't match the event" class of bugs.

### 4.2 Signature and wire form

```text
EventSig = key_id u8[8] ‖ sig Sig            // every component signs id, context "nostr/event"
Locator  = ref_index uvar ‖ urls list<utf8>
Event    = body bytes ‖ EventSig ‖ locators list<Locator>
```

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/c9148a21da6b0a8a32ff60ead667ed479f11fc81d305ec7514e576ebd8ec5327.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/519d53fa5baa8ad2e49fa51df67529c0b46e3bba8d972209e04331a62a6a1303.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/3e9d00d88a794765472db796ca5cfae01ac68bf8febe6940a62a4c9f415fa1b1.svg">
  <img alt="An event on the wire. The body is six sections. Relays enforce and index the header, directives and refs; for fields, private and content they only check the encoding. The id is H(&quot;nostr/event&quot;, body). key_id and sig follow the body: sig holds a classical and a post-quantum signature, and each covers the id. Locators come last and are not signed, so relays may update them." src="https://cherry.cyberguy.fyi/155ee3ab6c4d6c9fc8ab287614fe479e53a4f719fe8b8e345d7660eec6a15f36.svg">
</picture>

The algorithms come from the hot key's entry in the key state, never from the event. Moving to a new signature algorithm changes key states, not the event format.

An anonymous event has `author` set to 32 zero bytes, `key_id` set to 8 zero bytes, and an empty `sig` list. Section 7 says where anonymous events are used.

### 4.3 Classes

| Class | Relay behavior |
|---|---|
| regular | stores the event |
| replaceable | keeps the newest event per `(author, kind)` |
| addressable | keeps the newest event per `(author, kind, d)` |
| ephemeral | forwards the event and doesn't store it |

Newest means the greatest `created_at`. A tie goes to the lowest id, compared bytewise.

The registry gives each kind one class. Relays follow the class in the header and don't need the registry. Clients MUST reject an event whose class differs from the registered class of its kind. Kind numbers carry no meaning from ranges.

### 4.4 Directives

```text
Directive = type uvar ‖ value bytes          // sorted by type, no duplicates
```

Directives are instructions to relays. A relay MUST reject an event that carries a directive type it doesn't know. A legacy relay that doesn't know `expiration` keeps the event forever and defeats what the author asked for. Rejection avoids that.

| Type | Name | Value | Relay behavior |
|---|---|---|---|
| 1 | `expiration` | `u64` milliseconds | MUST NOT serve the event after this time, SHOULD delete it |
| 2 | `relays` | `list<u8[32]>`, each `H("nostr/relay", normalized URL)` | accepts the event only if the hash of its own URL is in the list |
| 3 | `pow` | `target u8 ‖ nonce bytes` | the id MUST have at least `target` leading zero bits; relays MAY require a minimum |

`relays` replaces NIP-70 protected events without requiring a login. Anyone may submit the event, but only the listed relays accept it. The list holds hashes, so a relay reachable only through a secret URL path doesn't have that path published in every event. To normalize a URL, lowercase the scheme and host, remove the default port (443 for `wss`, 80 for `ws`), write an empty path as `/`, and remove the fragment. The path and query stay unchanged.

### 4.5 References

```text
Ref = relation uvar ‖ type uvar ‖ target bytes
```

| Type | Target | Layout of `target` |
|---|---|---|
| 1 | Event | `id u8[32]`, then `kind uvar` if the target is longer than 32 bytes |
| 2 | Identity | `nid u8[32]` |
| 3 | Address | `kind uvar ‖ author u8[32] ‖ d` (the remaining bytes) |
| 4 | Blob | `sha256 u8[32] ‖ size uvar ‖ mime` (the remaining bytes, UTF-8) |
| 5 | Topic | `namespace bytes ‖ value` (the remaining bytes, UTF-8, NFC) |
| 6 | Geo | geohash (the remaining bytes, geohash alphabet) |
| 7 | External | URI (the remaining bytes, UTF-8) |
| 8 | Mailbox | `tag u8[32]` |

- An empty Topic namespace means a hashtag, and its value MUST be lowercase. A namespaced Topic replaces the NIP-32 `L` and `l` tags.
- The optional kind on an Event target makes filters like "comments on events of kind X" possible without fetching the targets.
- Relays answer prefix queries on Geo targets. One ref replaces the repeated `g` tags at every precision.
- `relation` MUST NOT be 0. A list MUST NOT contain the same `(relation, type, target)` twice. Order is significant, because content segments point into the list by index.
- Relays index every ref by `(type, target)` and by `(relation, type, target)`. They do this even for relations and types they don't know, because the target is length-prefixed and they can index it as opaque bytes. Relays MAY cap the number of refs per event and advertise the cap.

| # | Relation | Meaning |
|---|---|---|
| 0 | reserved | invalid in events; means "any relation" in filters |
| 1 | `mention` | referenced inline, no structural meaning |
| 2 | `reply` | direct parent |
| 3 | `root` | thread root, paired with `reply` on every reply after the first |
| 4 | `quote` | embedded or quoted |
| 5 | `react` | reaction target |
| 6 | `repost` | reposted target |
| 7 | `delete` | deletion request for the target |
| 8 | `label` | label applied to the target |
| 9 | `member` | list membership |
| 10 | `report` | report about the target |
| 11 | `pay` | payment target |
| 12 | `about` | subject of this event, for example a comment on an External target |
| 13 | `deliver` | delivered to the target mailbox |

A relation means the same thing for every target type. `reply` works the same on an Event, an Address or an External target. A client that meets an unknown relation treats the ref as a plain reference.

### 4.6 Fields

```text
Field = number uvar ‖ value bytes            // sorted by number, no duplicates
```

The value's inner encoding depends on the type the schema declares:

| Schema type | Inner encoding |
|---|---|
| `uint` | `uvar` |
| `int` | zigzag `uvar` |
| `bool` | `u8`, 0 or 1 |
| `bytes`, `utf8` | the raw bytes |
| `ref` | `uvar` index into `refs` |
| `list<T>` | `list<T>` |
| `struct` | `list<Field>` |

Numbers 1 to 127 are global fields, defined once for every kind. Numbers from 128 up are defined by each kind's schema. Each kind's NIP ships a machine-readable schema, so clients can generate code instead of parsing by hand. Relays never parse fields, and clients skip fields they don't know.

First set of global fields:

| # | Name | Type |
|---|---|---|
| 1 | `alt` | `utf8`, fallback text for clients that don't know the kind |
| 2 | `client` | `utf8` |
| 3 | `content_warning` | `utf8` |
| 4 | `title` | `utf8` |
| 5 | `summary` | `utf8` |
| 6 | `image` | `ref` to a Blob |
| 7 | `media` | `list<struct{ blob ref, alt utf8, width uint, height uint, blurhash utf8 }>` |
| 8 | `legacy_id` | `bytes`, the 32-byte id of a legacy event this event republishes |

### 4.7 Content

Content type 1 (segments) is for notes, chat and comments:

```text
Segment = 0x00 ‖ text utf8
        | 0x01 ‖ index uvar ‖ label utf8     // empty label means no label
```

`"gm @alice, see this"` is encoded as `[Text("gm "), Ref(1), Text(", see this")]`, where ref 1 is alice's Identity.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/ab0e51fdeed6b016a6b0fc7dc37cd51dfece6bfe4cf1b43b81aa8b8b06a14f6c.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/459ee80049f8a05789b6158ccfba1bd3ffa8d3e057d3bd1ae75b0f80a1eabc5d.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/1f7cecc61d4b50d63af30d8470593da8cf6bc58294a59a3f300ee07558b43524.svg">
  <img alt="Content segments for &quot;gm @alice, see this&quot;: Text(&quot;gm &quot;), Ref(1) and Text(&quot;, see this&quot;). Ref(1) points at entry 1 of the refs list, a mention of the Identity alice; entry 0 is a reply to an event. The rendered line shows gm @alice, see this, with @alice highlighted: the client fills in alice's current name from ref 1." src="https://cherry.cyberguy.fyi/daeaf8402d6e0b55c25c8d840b4f878497db130ff4fd5da77ef7eedc16eeded1.svg">
</picture>

- There are no offsets or lengths to compute, so mentions can't drift. Text segments are literal and need no escaping.
- Canonical form: no empty Text segment and no two Text segments in a row. Encoders merge them, and decoders reject anything else.
- A Ref index outside `refs` makes the event malformed. Relays don't parse content, so clients MUST check this.
- A client renders a Ref segment from its target, for example the current display name or a preview card. If it doesn't know the target type, it renders `label`, or `[reference]` when there is no label.
- Bare URLs stay as text, and clients auto-link them as they do today. A URL becomes an External ref only when the author wants a label or wants it indexed.

Content type 2 (markdown) is for long-form text. Links and images point into `refs` with `ref:N` URIs, which every markdown parser already handles:

```md
see [alice](ref:1) and ![diagram](ref:2)
```

Splitting markdown into segments would break parsing when a reference sits inside emphasis or a list item, so markdown kinds keep their text whole.

### 4.8 Private section

`private` holds an encrypted `refs ‖ fields ‖ content_type ‖ content`. Ref segments and `ref:N` links in private content point into the private refs. Relays don't index private refs. The kind defines who can decrypt the section (section 7).

### 4.9 Locators

Locators are hints for fetching a referenced event or blob: relay URLs or Blossom server URLs. They are not signed, so a relay or client can update them without anyone signing the event again.

Unsigned locators can't break integrity, because event ids and blob hashes verify themselves. A relay could still inject a tracking URL. Clients MUST fetch only from locators that also appear on the author's signed relay or server list, and treat every other locator as a hint they don't follow automatically.

## 5. Relay validation

On `EVENT`, a relay MUST:

1. Decode the body under the canonical rules in section 2.2, and reply `invalid` on failure.
2. If `author` is 32 zero bytes, the event is anonymous. Reject it with `invalid` if its class is replaceable or addressable, then skip to step 5. Otherwise load the author's key state. If the relay has none, reply `unknown-author`. The client then sends `STATE` and retries.
3. Find `key_id` among the hot keys, then in the retired-key lists the state names. If the key isn't found and the relay lacks one of those lists, reply `unknown-key`. The client then sends `RETIRED_KEYS` and retries. Reject with `key-not-valid` if the key isn't found at all, if it is compromised, if `created_at` is later than `not_after` (or `retired_at` for a retired key), or if `kind` isn't in the key's `kinds` list.
4. Verify every component signature over the computed id.
5. Reject with `unknown-directive` if the event carries a directive type the relay doesn't know, then enforce every known directive.
6. Store the event according to its class, and index its refs.

For a signed event, the checks run in this order. An anonymous event skips the key and signature checks: after the encoding check, the relay rejects it if it is replaceable or addressable, then checks its directives.

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#32383f"
    primaryTextColor: "#ffffff"
    primaryBorderColor: "#6e7781"
    secondaryColor: "#32383f"
    tertiaryColor: "transparent"
    lineColor: "#8c959f"
    textColor: "#6e7781"
    titleColor: "#6e7781"
    actorLineColor: "#8c959f"
    clusterBkg: "transparent"
    clusterBorder: "#8c959f"
    edgeLabelBackground: "#32383f"
    noteBkgColor: "#32383f"
    noteBorderColor: "#6e7781"
    noteTextColor: "#ffffff"
    sequenceNumberColor: "#ffffff"
  sequence:
    mirrorActors: false
---
flowchart TD
  A["Signed EVENT"] --> B("Canonical?")
  B -- "no" --> R1["invalid"]
  B -- "yes" --> D("Key state stored?")
  D -- "no" --> R2["unknown-author"]
  D -- "yes" --> E("key_id found?")
  E -- "no, list missing" --> R3["unknown-key"]
  E -- "no" --> R4["key-not-valid"]
  E -- "yes" --> F("Key valid for event?")
  F -- "no" --> R5["key-not-valid"]
  F -- "yes" --> S("Signature valid?")
  S -- "no" --> R6["bad-signature"]
  S -- "yes" --> G("Directives known?")
  G -- "no" --> R7["unknown-directive"]
  G -- "yes" --> H["Store, index refs"]
```

When a newer key state marks a key compromised, the relay deletes every event that key signed.

The relay needs no kind schemas or field definitions to do any of this, and needs a registry update only for new directive types and signature algorithms.

## 6. Transport

### 6.1 Negotiation

Clients connect over WebSocket and request the subprotocol `nostr`. Legacy relays don't select a subprotocol, so a client that finds `ws.protocol !== "nostr"` treats the relay as legacy. Nothing in this format is ever sent to a legacy relay.

Each WebSocket binary message carries one frame:

```text
Frame = type u8 ‖ payload
```

### 6.2 Frames

| Type | Direction | Name | Payload |
|---|---|---|---|
| 0x01 | to relay | `EVENT` | `Event` |
| 0x02 | to relay | `REQ` | `sub_id bytes ‖ list<Filter>` |
| 0x03 | to relay | `CLOSE` | `sub_id bytes` |
| 0x04 | to relay | `STATE` | `SignedState` |
| 0x05 | to relay | `GET_STATE` | `list<u8[32]>` of nids |
| 0x06 | to relay | `RETIRED_KEYS` | `RetiredKeys` |
| 0x07 | to relay | `GET_RETIRED_KEYS` | `list<u8[32]>` of retired-key list hashes |
| 0x08 | to relay | `COUNT` | `sub_id bytes ‖ list<Filter>` |
| 0x81 | to client | `EVENT` | `sub_id bytes ‖ Event` |
| 0x82 | to client | `EOSE` | `sub_id bytes` |
| 0x83 | to client | `OK` | `id u8[32] ‖ code uvar ‖ message utf8` |
| 0x84 | to client | `CLOSED` | `sub_id bytes ‖ code uvar ‖ message utf8` |
| 0x85 | to client | `STATE` | `SignedState` |
| 0x86 | to client | `RETIRED_KEYS` | `RetiredKeys` |
| 0x87 | to client | `COUNT` | `sub_id bytes ‖ count uvar` |
| 0x88 | to client | `NOTICE` | `utf8` |
| 0x89 | to client | `MISSING` | `list<u8[32]>` of requested nids or hashes the relay doesn't have |

- A relay MUST accept a valid `STATE` even if it doesn't yet hold every retired-key list the state names. Until the client uploads a missing list, events signed by keys in that list get `unknown-key`.
- A relay accepts `RETIRED_KEYS` only if its hash appears in a key state it stores. The list needs no signature, because the signed state commits to its hash.
- After answering a `GET_STATE` or `GET_RETIRED_KEYS`, the relay sends one `MISSING` frame listing the requested nids or hashes it doesn't have. An empty list means it had all of them. Clients ask another relay for anything listed.
- When a relay holds two conflicting states for an identity, it returns both to `GET_STATE`.

A relay asks for key data only when it needs it:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#32383f"
    primaryTextColor: "#ffffff"
    primaryBorderColor: "#6e7781"
    secondaryColor: "#32383f"
    tertiaryColor: "transparent"
    lineColor: "#8c959f"
    textColor: "#6e7781"
    titleColor: "#6e7781"
    actorLineColor: "#8c959f"
    clusterBkg: "transparent"
    clusterBorder: "#8c959f"
    edgeLabelBackground: "#32383f"
    noteBkgColor: "#32383f"
    noteBorderColor: "#6e7781"
    noteTextColor: "#ffffff"
    sequenceNumberColor: "#ffffff"
  sequence:
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant C as Client
  participant R as Relay
  C->>R: EVENT
  R-->>C: OK unknown-author
  C->>R: STATE
  C->>R: EVENT
  R-->>C: OK ok
  Note over C,R: Later: an event by a retired key
  C->>R: EVENT
  R-->>C: OK unknown-key
  C->>R: RETIRED_KEYS
  C->>R: EVENT
  R-->>C: OK ok
```

A client verifying an older event falls back to another relay for anything listed in `MISSING`:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#32383f"
    primaryTextColor: "#ffffff"
    primaryBorderColor: "#6e7781"
    secondaryColor: "#32383f"
    tertiaryColor: "transparent"
    lineColor: "#8c959f"
    textColor: "#6e7781"
    titleColor: "#6e7781"
    actorLineColor: "#8c959f"
    clusterBkg: "transparent"
    clusterBorder: "#8c959f"
    edgeLabelBackground: "#32383f"
    noteBkgColor: "#32383f"
    noteBorderColor: "#6e7781"
    noteTextColor: "#ffffff"
    sequenceNumberColor: "#ffffff"
  sequence:
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant C as Client
  participant A as Relay A
  participant B as Relay B
  C->>A: GET_STATE [nid]
  A-->>C: STATE
  A-->>C: MISSING []
  Note over C: key_id is not in hot
  C->>A: GET_RETIRED_KEYS [h1, h2]
  A-->>C: RETIRED_KEYS (h1)
  A-->>C: MISSING [h2]
  C->>B: GET_RETIRED_KEYS [h2]
  B-->>C: RETIRED_KEYS (h2)
  B-->>C: MISSING []
  Note over C: verifies the event against the retired key
```

### 6.3 Reason codes

Machines read the code. The `message` string is for people.

| Code | Name |
|---|---|
| 0 | `ok` |
| 1 | `duplicate` |
| 2 | `invalid` |
| 3 | `bad-signature` |
| 4 | `unknown-author` |
| 5 | `unknown-key` |
| 6 | `key-not-valid` |
| 7 | `unknown-directive` |
| 8 | `restricted` |
| 9 | `rate-limited` |
| 10 | `too-large` |
| 11 | `pow-required` |
| 12 | `error` |

### 6.4 Filters

```text
RefMatch = relation uvar ‖ type uvar ‖ target bytes      // relation 0 matches any relation

Filter =
  ids      list<u8[32]>
  authors  list<u8[32]>
  kinds    list<uvar>
  d        list<bytes>
  refs     list<RefMatch>
  geo      list<utf8>        // geohash prefixes
  since    u64               // 0 means unset
  until    u64               // 0 means unset
  limit    uvar              // 0 means unset
```

A filter matches an event only if every non-empty field matches. A field matches if any of its values matches. A `REQ` matches an event if any of its filters does.

### 6.5 Connections

There is no login. A relay learns who a client is only from the signed events the client publishes over that connection.

- Clients SHOULD read over a different connection from the one they publish signed events on. Otherwise the relay can tie everything the client reads to the identity that published.
- Clients SHOULD publish anonymous events over a connection that carries no signed events, for the same reason.
- Separate connections don't hide a shared IP address. Clients that need that use Tor or a VPN.

## 7. Encryption

- Accounts have no static KEM key. NIP-44 between long-lived keys has no forward secrecy, and a post-quantum KEM doesn't fix that.
- Each device publishes key packages signed by its hot key. They contain X-Wing init keys, and the device rotates them without the cold roots.
- Direct messages and groups run MLS (Marmot), with an X-Wing-based ciphersuite and the device's hybrid hot key as its signature key. Each credential is bound to the `nid` through the hot key certificate in the key state. A companion spec defines the details.
- MLS messages are anonymous events (section 4.2). MLS already authenticates the sender inside the ciphertext, so an outer signature would only tell the relay who sent the message. Relays MAY require a `pow` directive on anonymous events to limit spam. Anonymous events SHOULD carry an `expiration` directive, because nobody can delete them.
- Encrypted messages never point at a recipient's or member's nid. Each message carries one ref with relation `deliver` and a Mailbox target. Group messages use a mailbox tag exported from the group's MLS secrets with the label `nostr/mailbox`. The tag changes every epoch, so outsiders can't link messages across epochs or tell which group a message belongs to. Members subscribe to the current tag.
- A key package carries a random mailbox tag for first contact. Welcome messages are delivered to that tag. Anyone who fetches the key package can count the Welcomes its owner receives, but can't read them.
- Private sections the account encrypts for itself (private list entries, drafts) use an account data key. The account's own devices share that key through an MLS group that contains only them.
- No encrypted payload goes to legacy relays during the overlap. Until binary relays are running, direct messages remain exposed to harvest-now, decrypt-later attacks. That is the cost of not adding hybrid encryption to legacy events.

Mailbox tags across an MLS epoch change:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#32383f"
    primaryTextColor: "#ffffff"
    primaryBorderColor: "#6e7781"
    secondaryColor: "#32383f"
    tertiaryColor: "transparent"
    lineColor: "#8c959f"
    textColor: "#6e7781"
    titleColor: "#6e7781"
    actorLineColor: "#8c959f"
    clusterBkg: "transparent"
    clusterBorder: "#8c959f"
    edgeLabelBackground: "#32383f"
    noteBkgColor: "#32383f"
    noteBorderColor: "#6e7781"
    noteTextColor: "#ffffff"
    sequenceNumberColor: "#ffffff"
  sequence:
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant A as Alice
  participant R as Relay
  participant B as Bob
  participant O as Outsider
  Note over A,B: Epoch 1, mailbox tag t1
  A->>R: event to t1
  R-->>B: event to t1
  Note over A,B: A commit starts epoch 2, tag t2
  B->>R: event to t2
  R-->>A: event to t2
  O->>R: REQ for every event
  R-->>O: events to t1 and t2
  Note over O: can't tell t1 and t2 are one group
  Note over R: sees one connection move from t1 to t2
```

## 8. Lists

Follows, mutes, bookmarks and relay sets are not giant tag arrays.

- Entry: an addressable event with `d = H("nostr/entry", type ‖ target)` and one ref with relation `member` pointing at the target.
- Removal: the same address with no refs, which is a tombstone.
- Snapshot: an optional replaceable event whose refs are the whole list as of its `created_at`. A client loads the snapshot, then applies the entries newer than it.

Two devices editing the list at the same time write different entries, so neither loses the other's change. The snapshot only speeds up loading. An entry newer than the snapshot wins over it.

Two devices that both start from the follow list `[bob, carol]`:

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#32383f"
    primaryTextColor: "#ffffff"
    primaryBorderColor: "#6e7781"
    secondaryColor: "#32383f"
    tertiaryColor: "transparent"
    lineColor: "#8c959f"
    textColor: "#6e7781"
    titleColor: "#6e7781"
    actorLineColor: "#8c959f"
    clusterBkg: "transparent"
    clusterBorder: "#8c959f"
    edgeLabelBackground: "#32383f"
    noteBkgColor: "#32383f"
    noteBorderColor: "#6e7781"
    noteTextColor: "#ffffff"
    sequenceNumberColor: "#ffffff"
  sequence:
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant P as Phone
  participant R as Relay
  participant L as Laptop
  rect rgba(207, 34, 46, 0.18)
  Note over P,L: Legacy kind 3: one replaceable list
  P->>R: list [bob, carol, alice]
  L->>R: list [bob, carol, dave]
  Note over P,L: The relay keeps the newer list, so alice is gone
  end
  rect rgba(31, 136, 61, 0.18)
  Note over P,L: Proposed: one record per entry
  P->>R: entry alice
  L->>R: entry dave
  Note over P,L: The relay keeps both entries
  end
```

## 9. Migration

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/320a114397a5d7ffe11fcc28abd6e60ffa4454157ee2e3bcd2bfa7bb38b8895c.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/2a62be4710787f6705562c15c1b8a447041dfedb5c15c5ab49d4b431951250aa.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/6bcb8e4601951c71c5b00f65ac0c651b160913314db330bd2cd86b5650067c67.svg">
  <img alt="The migration on two boundaries, T0 and T_cut. Before T0, legacy relays carry JSON events signed with secp256k1 and clients use legacy only. During the overlap, binary relays carry binary events signed with a classical and a post-quantum algorithm together beside legacy relays, clients publish to both, and link records are signed by both keys and timestamped in Bitcoin. After T_cut, clients ignore legacy relays and read binary only, and new links are ignored." src="https://cherry.cyberguy.fyi/9259035bcf73cefabcb2dc2f364eb1079c11bca72f0a0b3930cf598a85c7f6b3.svg">
</picture>

### 9.1 Overlap

Clients that publish to both protocols generate both formats from their own data model. They don't translate one wire format into the other. Legacy tags that this design doesn't define are not carried over.

### 9.2 Link records

The link proves that a legacy key and a new identity belong to the same person.

1. The user publishes a legacy event of a newly registered link kind, with the tag `["nid", <hex nid>]`, signed by the secp256k1 key.
2. The user publishes a binary event of kind `link`, addressable with `d = legacy_pk`, signed by a hot key. Its fields carry:

   ```text
   LinkBody = legacy_event bytes ‖ nid u8[32]   // the signed legacy event from step 1, byte for byte
   digest   = H("nostr/link", LinkBody)
   ```

3. The user timestamps `digest` with OpenTimestamps and puts the pending proof in the link event's `ots_proof` field. Once the proof reaches a block, the user publishes the link event again at the same address with the upgraded proof. `digest` doesn't cover the proof, so it stays the same.

`LinkBody` carries the whole legacy event, so a client can check a link after `T_cut` without any legacy relay.

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#32383f"
    primaryTextColor: "#ffffff"
    primaryBorderColor: "#6e7781"
    secondaryColor: "#32383f"
    tertiaryColor: "transparent"
    lineColor: "#8c959f"
    textColor: "#6e7781"
    titleColor: "#6e7781"
    actorLineColor: "#8c959f"
    clusterBkg: "transparent"
    clusterBorder: "#8c959f"
    edgeLabelBackground: "#32383f"
    noteBkgColor: "#32383f"
    noteBorderColor: "#6e7781"
    noteTextColor: "#ffffff"
    sequenceNumberColor: "#ffffff"
  sequence:
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant U as Client
  participant O as OpenTimestamps
  participant N as Binary relay
  participant L as Legacy relay
  U->>L: legacy link event, BIP-340 signed
  U->>O: digest
  O-->>U: pending proof
  U->>N: link event, pending proof
  Note over O: commits a Merkle root in a Bitcoin transaction
  U->>O: upgrade request
  O-->>U: proof up to the block header
  U->>N: link event again, upgraded proof
```

The digest covers the legacy signature on purpose. If it only covered the public key and the nid, an attacker could timestamp a link to a victim's key today and forge the secp256k1 signature after the curve breaks. Timestamping the signature bytes proves the signature existed before the cutoff.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/8084ff972ba2da8f4ff24f0fcd911b99741771b179282c5171914f98784f6432.svg">
  <source media="(max-width: 600px)" srcset="https://cherry.cyberguy.fyi/732854d73c46d371ce28cb4bfbdd4d475dbff16ec71c0ad9e287f4736ace80c1.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://cherry.cyberguy.fyi/5624f14d684183b7c46f4c0e817e0307e64ac3e64047f4ad9c9790b3e20878df.svg">
  <img alt="Why the link digest covers the legacy signature. If the digest covers only the key and the nid, an attacker timestamps a link to the victim's key before T_cut, forges the BIP-340 signature after secp256k1 breaks, and the attack works. If the digest covers the signature, the attacker has no signature to timestamp before the break; a signature forged afterwards gets a timestamp after T_cut, and the attack fails." src="https://cherry.cyberguy.fyi/40089726517314b2f9952f6ea72f46396638c17444d4ae069bf966dd21af32d4.svg">
</picture>

A client accepts a link only if all of these hold:

- `legacy_event` has a valid NIP-01 id and BIP-340 signature;
- its kind is the link kind and its `nid` tag equals `nid`;
- the OpenTimestamps proof puts `digest` in a Bitcoin block timestamped before `T_cut`.

Conflicting links:

- One legacy key links to one nid. If links to different nids exist, the one in the earliest block wins, and a tie goes to the lowest digest. Someone who stole the `nsec` and linked first wins that race. That can't be prevented, but the result is public.
- Several legacy keys may link to one nid.

### 9.3 Cutoff

`T_cut` is a calendar date fixed in the spec at `T0`, set well before any credible estimate of a quantum computer that breaks secp256k1. It is not "when Q-day happens". By the time that is known, forged legacy signatures can't be told apart from real ones.

After `T_cut`, clients stop reading legacy events. Follow lists were converted during the overlap through link records. Users may republish their own legacy events under their nid, using the `legacy_id` field. Accounts that never linked are gone.

## 10. Sizes

These are estimates for a 280-byte note with no tags, not measurements.

| Format | Approx. bytes |
|---|---|
| Legacy JSON, Schnorr | ~610 |
| NIP-XX: JSON plus base64 ML-DSA-44 tag | ~3,890 |
| Binary, BIP-340 + ML-DSA-44 | ~2,830 |
| Binary, BIP-340 + FN-DSA-512 | ~1,080 |

A key state with 30 BIP-340 + ML-DSA-44 hot keys and one SLH-DSA + BIP-340 root is about 49 KB. With a 2-of-3 root set of such keys it is about 57 KB, because two root signatures are attached. NIP-XX estimates 61 to 65 KB in base64.

## 11. Open questions

1. Dates for `T0` and `T_cut`.
2. Format of the machine-readable kind schemas.
3. Initial kind registry, and whether it reuses legacy kind numbers for equivalent kinds.
4. When hot keys move from ML-DSA-44 to FN-DSA-512 once FIPS 206 is final.
5. Where clients get Bitcoin block headers to verify OpenTimestamps proofs.
6. How relays advertise limits (ref count per event, event size, required PoW), the job NIP-11 does today.
7. Whether the classical requirement stays once a quantum computer breaks every registered classical algorithm, when the classical half adds bytes and no security.
