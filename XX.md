NIP-XX
======

Scruple Layer 1 Scrap Receipts
------------------------------

`draft` `optional`

This NIP defines `kind:9323`, a public Nostr event announcing a Layer 1 Scruple (`XSL`) on-chain payment ("Scrap") to a user or event, along with client-side chain verification and anti-replay rules.

## Motivation

Scruple Layer 1 is UTXO-based and non-interactive. When a sender pays a recipient's NIP-A3 (`kind:10133`) `["payto", "scruple", "xsl1..."]` address directly on-chain (e.g., via an NWC `scruple_l1` wallet or static QR scan), no receiver-side server exists to mint a receipt. A public `kind:9323` event lets the sender announce the transaction on Nostr while allowing any client to verify settlement trustlessly against the Scruple Layer 1 blockchain.

This NIP covers Layer 1 on-chain receipts and is orthogonal to Layer 2 Scruple eCash tipping (`kind:10022` / `kind:9322`). A user MAY advertise both `kind:10133` (L1) and `kind:10022` (L2).

## Units

All `amount` values are denominated in **grains**, where `1 XSL = 100,000,000 grains`, encoded as base-10 unsigned integer strings (e.g. `"100000000"`).

## Event Format (`kind:9323`)

A `kind:9323` event is signed by the **sender's Nostr key** (attributed Scrap) or an **ephemeral keypair** (anonymous Scrap, hiding the sender's `npub`).

```json
{
  "kind": 9323,
  "created_at": 1797400000,
  "tags": [
    ["p", "<recipient-pubkey-hex>"],
    ["e", "<target-note-id-hex>", "<relay-hint>"],
    ["txid", "<64-char-lowercase-hex>"],
    ["vout", "0"],
    ["amount", "100000000"],
    ["payto", "scruple", "xsl1..."]
  ],
  "content": "Nice post!"
}
```

| Tag | Required | Description |
|---|---|---|
| `p` | Yes | Recipient Nostr pubkey (64-char lowercase hex). |
| `e` | Optional | Target event ID being Scrapped (omit for profile-level Scraps). |
| `a` | Optional | Addressable event coordinate (`kind:pubkey:d`) when Scrapping an addressable event. |
| `txid` | Yes | 64-char lowercase hex Scruple L1 transaction ID. |
| `vout` | Yes | Base-10 non-negative output index (`0`, `1`, ...) paying the recipient. |
| `amount` | Yes | Amount paid in **grains** (base-10 unsigned integer string, at or above the node dust relay floor of `5,000` grains). |
| `payto` | Yes | `["payto", "scruple", "<xsl1...>"]` matching the output's recipient address. |

Clients MUST render `content` strictly as plain text (never unescaped HTML). Senders MUST NOT publish a `kind:9323` receipt until the underlying transaction is confirmed to be in the mempool or mined (never while broadcast status is uncertain).

## Client Verification & Anti-Replay Rules

Clients MUST NOT display unverified `kind:9323` receipts as settled payments:

1. **Signature & schema check:** Verify the Nostr event signature and confirm required tags (`p`, `txid`, `vout`, `amount`, valid `payto` Scruple address) are well-formed.
2. **Recipient target match:** Confirm the `payto` address matches a valid `["payto", "scruple", ...]` tag in the `p` pubkey's NIP-A3 (`kind:10133`) event (or warn if mismatched).
3. **On-chain output verification:** Query the transaction via Electuary (compact block filters + decoy fetches) or `scruple-electrum` and verify that output `vout` of `txid` pays `<address>` for **at least** `amount` grains.
4. **Settlement states:**
   - **Pending (0-conf):** Transaction is present in the mempool with no detected double-spend.
   - **Confirmed:** Transaction is mined and verified via SPV dual-root Merkle proof (`blockchain.transaction.get_merkle` returning `tx_branch` + `wt_root`, checking `header.merkle_root = BLAKE3("scruple-block-root-v1" || tx_root || wt_root)` against trusted headers per `scruple-electrum` `PROTOCOL.md`) or verified Electuary block filter + decoy fetch.
   - **Invalid / Rejected:** Drop or hide if the output does not match, `txid` disappears from mempool, or a double-spend is detected.
5. **Global replay guard & backdating protection:** Clients MUST deduplicate receipts globally by `(txid, vout)` (normalizing `e`-tag IDs to lowercase hex):
   - **Pre-target rejection:** When a receipt carries an `e` or `a` tag and the target event's timestamp is known, reject the receipt if `receipt.created_at` is earlier than `target_event.created_at`.
   - **Plausibility window:** Once `txid` is mined, reject any receipt whose `created_at` is earlier than `block_time - 3600`, or more than `600` seconds in the future.
   - **Conflict resolution (best-effort):** Because `kind:9323` carries no on-chain commitment to a Nostr event ID, multiple conflicting receipts citing the same `(txid, vout)` MUST be flagged as **contested**. Among remaining valid candidates, clients SHOULD prefer signers in the reader's follow graph and otherwise accept the earliest valid event (lowest `created_at`, tie-breaking by lowest event `id`).

## Privacy Considerations

- **Static tip addresses:** Because SQIsign Level 1 does not support homomorphic `xpub`/view-key derivation, serverless NIP-A3 discovery uses a static address. Users SHOULD treat `kind:10133` addresses as public tip jars and rotate them periodically.
- **Passive-reader privacy:** Clients SHOULD NOT fire unbatched third-party Electrum/node lookups for every scrolled note. Verify visible Scrap badges lazily or in batches, or route verification through privacy-preserving Electuary compact block filters / self-hosted infrastructure.
