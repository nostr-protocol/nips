NIP-XX
======

Bitcoin Block-Height Event Timestamps
-------------------------------------

`draft` `optional`

This NIP defines an optional `blockheight` event tag that records the Bitcoin mainnet block height—and optionally the corresponding block hash—at the time a Nostr event is authored.

## Motivation

Every Nostr event carries a Unix `created_at` timestamp reflecting local system clock time. Many Nostr clients and users prefer referencing Bitcoin timechain height alongside wall-clock time.

Additionally, embedding a recent Bitcoin block hash inside a signed event provides a cryptographic **not-before** lower bound: because a valid proof-of-work block hash cannot be predicted prior to being mined, an event committing to it could not have been signed before that block existed. Paired with [NIP-03](03.md) OpenTimestamps (**not-after** upper bound), an event can establish a verifiable creation window `[block_A, block_B]` without relay changes.

## Specification

### Tag Format

```json
["blockheight", "<height>"]
["blockheight", "<height>", "<blockhash>"]
```

- `<height>` (**required**): Base-10 non-negative integer string representing the Bitcoin mainnet block height (e.g., `"978525"`). MUST contain ASCII digits only (`0-9`), with no whitespace, sign, decimals, or grouping separators.
- `<blockhash>` (**optional**): 64-character lowercase hexadecimal Bitcoin mainnet block hash corresponding to `<height>`.

The tag name `blockheight` is intentionally multi-letter so relays do not index it under NIP-01 single-letter tag rules, avoiding index bloat and single-letter namespace collisions (consistent with `subject`, `content-warning`, `expiration`, and `client`).

### Example

```json
{
  "pubkey": "<pub-key>",
  "created_at": 1796320800,
  "kind": 1,
  "tags": [
    ["blockheight", "978525", "000000000000000000017a9c8e2b1f4a6d3c5e7f8a9b0c1d2e3f4a5b6c7d8e9f"]
  ],
  "content": "Tick tock, next block.",
  "id": "<event-id>",
  "sig": "<sig>"
}
```

### Applicable Event Kinds and NIP-57 Zaps

- Clients MAY attach a `blockheight` tag to any public event kind (e.g., `1`, `6`, `7`, `20`, `21`, `22`, `1068`, `1111`, `1311`, `6969`, `9734`).
- For public [NIP-57](57.md) Lightning Zaps, senders MAY attach `blockheight` to the `kind: 9734` zap request. To keep LNURL `GET` query strings compact, senders SHOULD omit `<blockhash>` on `kind: 9734` zap requests. Because LNURL servers typically do not copy unknown tags onto the resulting `kind: 9735` zap receipt, readers SHOULD extract `blockheight` from the embedded `description` `kind: 9734` event and MAY fall back to an outer `kind: 9735` `blockheight` tag if absent.
- Clients SHOULD NOT attach `blockheight` to:
  - Anonymous or private zaps (where optional tags can narrow the anonymity set via client fingerprinting).
  - Private or gift-wrapped events ([NIP-17](17.md) / [NIP-59](59.md)) where metadata minimization applies.
  - Scheduled future-dated events (where signing height does not match publish height).

## Verification and Trust Model

- **Height only (`["blockheight", "<height>"]`):** Self-attested metadata, equivalent in trust to `created_at`. Clients MAY display it as a secondary timestamp (e.g., `978,525`) but MUST NOT present it as cryptographically verified.
- **Height + hash (`["blockheight", "<height>", "<blockhash>"]`):** Cryptographic proof that the event was signed **at or after** `<height>` (not-before). It does NOT prove the event was signed *before* any later block; an author can always cite an older block hash. Clients SHOULD only display a verified indicator if `<blockhash>` has been checked against a local Bitcoin node, SPV headers, or a trusted header source and matches `<height>`.

## Client Behavior

- **Strict validation:** Readers MUST validate `<height>` as a bounded base-10 integer and silently ignore malformed tags. If `<blockhash>` is present, readers MUST validate that it is 64 lowercase hexadecimal characters before using it.
- **Fail open:** Clients SHOULD cache recent tip data and omit the `blockheight` tag cleanly if the tip source is unreachable, rather than blocking event publication.
- **Legacy compatibility and precedence:** `blockheight` is the only tag name this NIP defines; lowercase `block_height` is a legacy alias that some clients accept when parsing inbound events, and publishers MUST emit `blockheight`. When both spellings appear in one event, readers apply this deterministic precedence so the same event displays the same height everywhere:

  1. If a `blockheight` tag is present, it is authoritative; any `block_height` tag MUST be ignored.
  2. If no `blockheight` tag exists but a `block_height` tag does, readers MAY fall back to it and SHOULD label the height as legacy-sourced.
  3. If multiple `blockheight` tags are present, the first occurrence in tag order wins (the NIP-01 positional convention).
  4. If the winning entry carries a `<blockhash>`, verifying readers fetch the block header and compare: a hash that resolves to a different height invalidates the tag (treated as absent), and a verifying `(height, hash)` pair outranks any height offered without a verifiable hash.

  Publishers MUST NOT emit both spellings in one event. The precedence rules exist so third-party or malformed events cannot make clients disagree; they are not an invitation to keep the alias alive.

## Relay Behavior

No relay changes are required. Relays treat `blockheight` as a standard optional NIP-01 tag.

## Privacy Considerations

- **Opt-out required:** Because optional tags can contribute to client fingerprinting—particularly before broad multi-client adoption—clients MUST provide a user setting to disable `blockheight` tagging, and SHOULD automatically omit it on anonymous or private events even when the global setting is enabled.
- **Tip lookup privacy:** Clients SHOULD NOT query third-party block explorers directly on every publish action, as doing so leaks user IP addresses and publish timing. Clients SHOULD fetch tip height/hash from a local Bitcoin node, over Tor, or via a cached privacy-preserving proxy with no cookies or referrer headers.

## Reference Implementations

- Fire Wisp Web (`https://firewisp.de`)
- Fire Wisp Android (`https://github.com/mptfire/wisp`)
