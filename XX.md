NIP-XX
======

Scruple Tips
------------

`draft` `optional`

A **Scruple Tip** is a P2PK-locked [SIP-0002](https://github.com/scruple-money/sips/blob/master/sip-0002.md) post-quantum Scruple (`XSL`) eCash token (`scashA...`) published directly in a Nostr event, where the locked payment itself serves as the tip receipt.

Because the note is cryptographically locked to the recipient's SQIsign public key, tips can be sent asynchronously while the recipient is offline, with no zap server, LNURL endpoint, or interactive invoice flow.

## Motivation

[NIP-57](57.md) (Lightning Zaps) requires a live Lightning/LNURL server to generate invoices and sign receipts. [NIP-61](61.md) (Nutzaps) removes the server requirement for Cashu eCash using secp256k1 P2PK proofs.

This NIP defines an analogous, lightweight tipping mechanism for [Scruple (`XSL`)](https://github.com/scruple-money/scruple) federated post-quantum eCash ([SIP-0002](https://github.com/scruple-money/sips/blob/master/sip-0002.md)), using native SQIsign Round-3 Level 1 P2PK locks (`P2pkLock`), BLAKE3 commitment Merkle trees, and Winterfell FRI STARK swaps.

Amounts are denominated in **`grains`** (`1 XSL = 100,000,000 grains`).

## High-level flow

Alice wants to send a Scruple Tip of `5000` grains to Bob for an event `event-id-1`:

1. Alice reads Bob's `kind:0` profile metadata to obtain Bob's SQIsign receiving public key (`scruple_pk`) and accepted federations (`scruple_mints`).
2. On one of Bob's accepted federations, Alice swaps into a P2PK-locked SIP-0002 note (`P2pkLock`) locked to Bob's `scruple_pk` and encodes it as a portable `scashA...` (`TokenV1`) string.
3. Alice publishes a `kind:9322` Scruple Tip event containing the `scashA...` token to Bob's [NIP-65](65.md) read relays.
4. Other clients decode the `scashA...` token offline to display the tip immediately (and MAY optionally verify Merkle inclusion against the federation).
5. When Bob comes online, his client fetches `kind:9322` events tagging him and claims the tip via SIP-0002's mandatory swap-on-receipt (`POST /v1/swap`) using his SQIsign private key.

## Recipient Discovery (`kind:0` Metadata)

To receive Scruple Tips, a user adds two optional fields to their `kind:0` JSON metadata:

```json
{
  "name": "bob",
  "scruple_pk": "<166-char lowercase hex (83-byte SQIsign Round-3 Level 1 pubkey)>",
  "scruple_mints": [
    {
      "fed_id": "<64-char lowercase hex federation_id>",
      "url": "https://mint.example.com"
    }
  ]
}
```

* `scruple_pk`: **REQUIRED** to receive tips. An 83-byte SQIsign Round-3 Level 1 public key encoded as 166 lowercase hex characters. Clients SHOULD derive a dedicated SQIsign keypair for Nostr tips separate from other wallet keys.
* `scruple_mints`: **REQUIRED** non-empty array of federations the recipient explicitly agrees to accept tips from. Each entry specifies the federation's 32-byte `fed_id` (64 lowercase hex characters) and a gateway `url` (HTTPS or Tor `.onion`). Senders SHOULD NOT send tips on federations absent from this list.

## Scruple Tip Event (`kind:9322`)

Event `kind:9322` is a regular event published by the tipper, `p`-tagging the recipient and embedding the P2PK-locked `scashA...` token.

```json
{
  "kind": 9322,
  "pubkey": "<sender-nostr-pubkey>",
  "created_at": 1800000000,
  "content": "Great post!",
  "tags": [
    ["scash", "scashA..."],
    ["p", "<recipient-nostr-pubkey>"],
    ["u", "<64-hex-fed-id>", "https://mint.example.com"],
    ["amount", "5000"],
    ["e", "<tipped-event-id>", "<relay-hint>"],
    ["k", "1"]
  ]
}
```

* `.content`: Optional human-readable comment accompanying the tip.
* `.tags`:
  * `scash` (**REQUIRED**): A canonical SIP-0002 `TokenV1` string (`scashA...`) containing one or more `CompactNote` entries. Every note MUST include a `P2pkLock` descriptor (lock tag `0x01`) whose `receiver_pk` equals the recipient's advertised `scruple_pk`.
  * `p` (**REQUIRED**): The Nostr public key (32-byte hex) of the tip recipient.
  * `u` (**REQUIRED**): The 64-character lowercase hex `federation_id` matching the token's `fed_id`, optionally followed by the gateway URL. Indexing by `#u` allows recipients to query relays strictly for federations they accept.
  * `amount` (OPTIONAL): Total tip amount in `grains` as a base-10 integer string for lightweight display. Clients that decode `scash` MUST treat the sum of decoded note amounts as authoritative over this tag.
  * `e` (OPTIONAL): Event ID of the tipped event, with an optional relay hint.
  * `a` (OPTIONAL): Addressable event coordinate (`<kind>:<pubkey>:<d-identifier>`) if tipping a replaceable/addressable event.
  * `k` (OPTIONAL): Stringified kind of the tipped event.

## Sending a Scruple Tip

1. Fetch the recipient's `kind:0` event and verify both `scruple_pk` (valid 83-byte SQIsign public key) and `scruple_mints` are present.
2. Select a federation listed in `scruple_mints` (verifying its `3M > 2N` BFT quorum safety and `federation_id` per SIP-0002).
3. Construct a `P2pkLock`:
   * `receiver_pk`: Recipient's `scruple_pk`.
   * `locktime`: Senders SHOULD set `locktime = 0` for irrevocable public tips. A non-zero `locktime` (Unix seconds, evaluated strictly against the federation's BFT `epoch_timestamp`) with a sender `refund_pk` MAY be used for expiring/refundable tips.
   * `refund_pk`: All-zero bytes (`[0u8; 83]`) when `locktime == 0`, or the sender's 83-byte SQIsign public key when `locktime > 0`.
4. Ensure the tip amount is strictly greater than the federation's `swap_fee_grains` so the recipient can claim the note. (L2 eCash tips are not subject to Scruple L1's 5,000-grain dust floor.)
5. Execute a SIP-0002 `POST /v1/swap` producing the locked note and encode it as `TokenV1` (`scashA...`).
6. Publish the `kind:9322` event to the recipient's [NIP-65](65.md) read relays (and any relays relevant to the tipped event).

### Anonymous Tips

Because SIP-0002 swaps use zero-knowledge Winterfell FRI STARK proofs, the newly created note is unlinkable to the sender's previous notes. A sender wishing to tip anonymously MAY sign and publish the `kind:9322` event using a fresh ephemeral Nostr keypair.

## Receiving and Claiming Tips

Recipient clients SHOULD subscribe to their read relays filtering by `#p` and their accepted `#u` federation IDs:

```json
{
  "kinds": [9322],
  "#p": ["<my-nostr-pubkey>"],
  "#u": ["<accepted-fed-id-1>", "<accepted-fed-id-2>"]
}
```

For each incoming `kind:9322` event:

1. Decode the `scash` tag strictly per SIP-0002 `TokenV1` framing (verifying `scashA` prefix, unpadded Base64url, 4-byte BLAKE3 checksum, canonical varints, and note bounds).
2. Confirm `token.fed_id` is in the user's accepted federations and every note carries a `P2pkLock` whose `receiver_pk` matches the user's `scruple_pk`.
3. Immediately perform SIP-0002 **mandatory swap-on-receipt** (`POST /v1/swap`), signing `spend_digest` with the user's SQIsign private key to move the funds into a fresh HD-derived note backed by the user's recovery seed.
4. Record claimed `(fed_id, tree_id, leaf_index)` tuples locally so already-redeemed tips are not retried.

To reduce STARK proving overhead and fees when receiving many small tips, recipient clients MAY batch up to 4 notes (`MAX_SWAP_INPUTS`) sharing the same `(fed_id, tree_id)` into a single `/v1/swap` request.

## Displaying and Verifying Tips

Observer clients rendering tips on a post or profile MAY operate in either of two modes depending on their latency and trust requirements.

### Mode 1: Fast Offline Display (Default)

Clients can display tips with **zero HTTP requests** to any mint:

1. Strictly decode the `scash` tag (`TokenV1`) and verify its 4-byte BLAKE3 checksum.
2. Verify `token.fed_id` matches the `u` tag and is listed in the recipient's `kind:0` `scruple_mints` (ignoring tips from unlisted federations).
3. Verify every `CompactNote` includes a `P2pkLock` (`0x01`) with `receiver_pk == recipient.scruple_pk`.
4. Clients SHOULD ignore (or visually distinguish) notes with `locktime > 0`, as the sender can reclaim them after `locktime` expires.
5. Deduplicate notes strictly by `(fed_id, tree_id, leaf_index)` across events so copied tokens are not double-counted, then sum `note.amount` in `grains`.

### Mode 2: Optional Cryptographic Mint Verification

Clients that require strong anti-spoofing (for example, on high-value tips or tip leaderboards) MAY additionally verify note existence directly against the federation:

1. Fetch `GET /v1/info` from the federation gateway and verify `3M > 2N` quorum safety and `federation_id`.
2. For each `CompactNote`, recompute locally per SIP-0002:
   ```text
   note_id     = BLAKE3("scruple-ecash-noteid-v1" || secret)
   lock_hash   = BLAKE3("scruple-ecash-p2pk-v1" || receiver_pk || u64_le(locktime) || refund_pk)
   cm          = BLAKE3("scruple-ecash-cm-v1" || fed_id || u32_le(tree_id) || u64_le(amount) || lock_hash || note_id)
   merkle_leaf = BLAKE3("scruple-ecash-mleaf-v1" || cm)
   ```
3. Fetch the 1,024-leaf privacy subtree `GET /v1/merkle/subtree/{tree_id}/{leaf_index / 1024}`, verify at least `M` distinct NIST FIPS-204 ML-DSA-65 guardian signatures over the attested `anchor_root`, and verify `merkle_leaf` is committed at `leaf_index`.

Because subtrees cover 1,024 leaves and are immutable per epoch, observer clients can cache subtree responses across many tips.

## Security and Privacy Considerations

* **Theft Resistance:** Publishing a P2PK-locked `scashA...` token on public relays does **not** allow observers to steal the funds. SIP-0002 constrains each spent note's `lock_hash` in the STARK proof (`in_lock_hashes`) and requires a valid SQIsign signature from `receiver_pk` over `spend_digest` before the federation accepts a swap or melt. If `locktime == 0`, not even the sender can reclaim the tip.
* **Spoofing Trade-off in Offline Mode:** Clients using only Mode 1 (offline display) cannot detect fabricated or already-spent `scashA...` tokens, similar to how unverified receipts behave on Nostr today. Mode 2 provides full cryptographic proof of note issuance on demand without changing the event format.
* **Claim-Time Observability:** Because `scashA...` includes each note's `secret`, third-party observers can compute the note's nullifier (`nf = BLAKE3("scruple-ecash-nf-v1" || fed_id || u32_le(tree_id) || cm || secret)`) and query `POST /v1/checkstate` to observe whether and when the recipient claimed the tip. Users who require complete privacy over claim timing SHOULD instead send bearer `scashA...` tokens over [NIP-17](17.md) private direct messages.
* **Commitment Tree Sunset:** SIP-0002 commitment trees rotate at 75% capacity and retired trees are pruned after `sunset_unix` (`410 Gone`). Recipients SHOULD sweep incoming tips periodically before tree retirement.

## References

* [SIP-0002: Post-Quantum Federated Scruple eCash](https://github.com/scruple-money/sips/blob/master/sip-0002.md)
* [scruple-mint Reference Implementation (`scruple-cash-core`, `scruple-cash-wallet`)](https://github.com/scruple-money/scruple-mint)
