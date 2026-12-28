# NIP-NT

## Nostr Torrents

`draft` `optional` `relay`

`NT` is a working identifier, not an assigned NIP number. This proposal
describes the SHA-256 torrent identifier and Nostr discovery events. It does not change NIP-01 event structure or define a new relay
message.

## Abstract

This NIP defines a Nostr discovery convention for peers serving the same
torrent. The torrent identifier is the SHA-256 digest of the bencoded `info`
dictionary, represented as 64 lowercase hexadecimal characters. Peers advertise
that identifier with an addressable kind `30600` event, discover matching
announcements with a `#d` filter, and establish a direct connection using
[NIP-AC](./AC.md) [NIP-AC PR](https://github.com/nostr-protocol/nips/pull/2461). 

The torrent's metadata and pieces are exchanged after the WebRTC connection is
established. This NIP specifies the hash profile and Nostr discovery envelope,
not the complete data-channel wire protocol.

## SHA-256 torrent profile

### Infohash

For a torrent, an implementation MUST calculate the infohash as:

```text
infohash_bytes = SHA-256(bencode(info_dictionary))
infohash       = lowercase_hex(infohash_bytes)
```

`info_dictionary` is the torrent's bencoded `info` dictionary, encoded using
canonical bencoding. The hash is over that dictionary only, not the complete
`.torrent` file or its top-level metadata. The digest is 32 bytes and its
hexadecimal representation is exactly 64 characters.

Accept only 64-character hexadecimal torrent identifiers and
normalize them to lowercase. A receiver MUST verify that downloaded metadata's
`info` dictionary hashes to the requested infohash before accepting it.

### Piece hashes

In the SHA-256 profile, `info.pieces` is a byte string formed by
concatenating one 32-byte SHA-256 digest per piece, in piece order. Each digest
is calculated over the corresponding piece data. The byte-string length MUST
therefore be divisible by 32. Piece length and file layout are supplied by the
usual `info` dictionary fields.

This differs from conventional BitTorrent metadata, which uses SHA-1 for the
infohash and 20-byte piece hashes. A conventional BitTorrent implementation
MUST NOT interpret a Nostr Torrent infohash or its piece hashes as standard
BitTorrent SHA-1 values.

### Magnet URI compatibility

Serialize a torrent as:

```text
magnet:?xt=urn:btih:<64-character SHA-256 infohash>
```

This is not the standard `urn:btih` SHA-1 representation; ordinary
BitTorrent clients may reject it or calculate a different identifier.
Implementations MUST use the hash definition in this NIP rather than infer the
algorithm from the `btih` label alone.

## Nostr announcements

A peer advertising a torrent MUST publish an addressable kind `30600` event.
The event MUST contain:

- A `d` tag whose value is the torrent's 64-character infohash.
- An `x` tag whose value is the same infohash and whose third element is
  `sha256`.

Clients MAY append a host value as the fourth element of the `x` tag. It MAY also
include `name`, `size`, and `plen` tags. These are string values for
the torrent name, total size in bytes, and piece length, respectively. The
optional `m` tag and event content are application metadata.

```json
{
  "kind": 30600,
  "pubkey": "<announcing peer pubkey>",
  "tags": [
    ["d", "<64-character SHA-256 infohash>"],
    ["x", "<64-character SHA-256 infohash>", "sha256"],
    ["name", "example.bin"],
    ["size", "1048576"],
    ["plen", "16384"]
  ],
  "content": "",
  "created_at": 1796342400
}
```

Kind `30600` is addressable. The `d` value identifies the torrent for that
author, so a newer announcement with the same `d` replaces that author's prior
announcement under NIP-01 addressable-event rules. A peer MAY publish an
announcement only while it is prepared to serve the advertised torrent.

To discover peers, clients SHOULD subscribe to kind `30600` and kind `5`
events matching the infohash:

```json
["REQ", "<subscription id>", {
  "kinds": [30600, 5],
  "#d": ["<64-character SHA-256 infohash>"]
}]
```

Each matching kind `30600` event identifies an announcing peer by its `pubkey`.
Clients SHOULD ignore their own announcements. A client MAY automatically
connect to discovered peers using [NIP-AC](./NIP-AC.md).

## Connecting and stale announcements

When a NIP-AC `connect` request is associated with a torrent, its `d` tag MUST
contain the exact infohash used for discovery. A responder MUST check that it
currently has that torrent before accepting the request. If it does not, it
SHOULD retract its stale announcement and MUST NOT proceed with the torrent
connection.

The requester MAY retain the infohash when retrying the connection so the
responder can apply the same check. A retraction is a NIP-09 kind `5` deletion
request authored by the announcer. It SHOULD include the addressable coordinate
`30600:<announcer pubkey>:<infohash>`, the `k` tag `30600`, and a `d` tag
echoing the retracted infohash:

```json
{
  "kind": 5,
  "pubkey": "<announcing peer pubkey>",
  "tags": [
    ["a", "30600:<announcing peer pubkey>:<64-character SHA-256 infohash>"],
    ["k", "30600"],
    ["d", "<64-character SHA-256 infohash>"]
  ],
  "content": "No longer serving this torrent",
  "created_at": 1796342401
}
```

The `d` tag allows clients with an active discovery subscription to observe
that the peer no longer serves the torrent and stop retrying it. Clients MUST
honor a valid retraction from the announcing peer for that identifier.

## Relationship to NIP-AC

NIP-NT defines torrent identity, peer discovery, and the torrent context carried
by the connect request. NIP-AC defines the WebRTC signaling messages used to
establish the direct peer connection. Torrent metadata and piece exchange take
place over that connection and are outside the Nostr event format defined
here.
