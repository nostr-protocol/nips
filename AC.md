# NIP-AC

## Nostr Signaling for WebRTC

`draft` `optional` `relay`

`AC` is a working identifier, not an assigned NIP number. This proposal
describes a WebRTC signaling convention. The use of
kind `21600` is provisional and requires coordination with the NIPs registry
before publication as an assigned NIP.

## Abstract

This NIP defines how peers use signed Nostr events relayed over Nostr to
bootstrap a direct WebRTC connection. A single ephemeral event kind carries
reachability pings, connection requests, SDP offers and answers, and ICE
candidates. A `p` tag addresses each message to its recipient, an `op` tag
identifies the operation, and an `e` tag correlates messages with the initiating
connection request.

## Terminology

- **Requester**: the peer that publishes a `connect` event.
- **Responder**: the peer that receives the `connect` event and creates the
  initial offer.
- **Session**: one WebRTC connection attempt, identified by the `connect`
  event's id.

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are
normative requirements.

## Event format

Every signaling operation uses kind `21600`, in NIP-01's ephemeral event-kind
range. Events are ordinary signed Nostr events. The signer is identified by the
event's `pubkey`; clients MUST verify events according to NIP-01 before acting
on them.

Each event MUST contain exactly one `p` tag naming its recipient and exactly
one `op` tag naming its operation. The order of tags is not significant.

```json
{
  "kind": 21600,
  "pubkey": "<sender pubkey>",
  "tags": [
    ["p", "<recipient pubkey>"],
    ["op", "connect"]
  ],
  "content": "",
  "created_at": 1796342400
}
```

The operation MUST be one of `ping`, `pong`, `connect`, `offer`, `answer`, or
`candidate`. Implementations MUST NOT use separate event kinds for these
operations under this proposal. Relays SHOULD broadcast matching events and
MUST NOT retain ephemeral events, as specified by NIP-01. Consequently, peers
need to be online and subscribed while signaling takes place.

### Ping and pong

A `ping` checks whether a peer is reachable through a relay. Its content MUST
be empty and it MUST NOT contain an `e` tag.

```json
{
  "kind": 21600,
  "pubkey": "<requester pubkey>",
  "tags": [
    ["p", "<responder pubkey>"],
    ["op", "ping"]
  ],
  "content": "",
  "created_at": 1796342400
}
```

A peer receiving a ping SHOULD respond with a `pong`. The pong MUST address the
requester and include an `e` tag containing the ping event id. Its content MUST
be empty.

```json
{
  "kind": 21600,
  "pubkey": "<responder pubkey>",
  "tags": [
    ["p", "<requester pubkey>"],
    ["e", "<ping event id>"],
    ["op", "pong"]
  ],
  "content": "",
  "created_at": 1796342401
}
```

The requester SHOULD measure round-trip time from local send and receive
timestamps. Event timestamps MAY be used as an estimate when local timing data
is unavailable. Once a WebRTC data channel is open, implementations MAY measure
latency over that channel instead; prefer its Wire-level ping/pong for
connected peers and uses Nostr ping/pong when no data channel is available.

### Connect request

A requester initiates a session by publishing a `connect` event. Its content
MUST be empty. The event id becomes the session id; the connect event itself
does not carry an `e` tag.

An application MAY include a `d` tag to identify the context for the
connection. Its meaning is application-specific. In the Nostr Torrents profile,
`d` contains the torrent's 64-character hexadecimal SHA-256 infohash (see
[NIP-NT](./NIP-NT.md)).

```json
{
  "kind": 21600,
  "pubkey": "<requester pubkey>",
  "tags": [
    ["p", "<responder pubkey>"],
    ["d", "<application context>"],
    ["op", "connect"]
  ],
  "content": "",
  "created_at": 1796342400
}
```

The `d` tag MAY be omitted when the connection is not tied to an application
context.

### Offer, answer, and ICE candidate

In the connection flow defined here, the responder publishes the offer after
receiving a connect request. The requester publishes the answer. Both sides
MAY publish any number of candidate events while ICE gathers candidates.

Each offer, answer, and candidate event MUST include an `e` tag containing the
connect event id. Its `p` tag MUST identify the other peer. The event content
contains a JSON-encoded payload.

The offer and answer payloads are JSON objects with these fields:

| Field | Meaning |
| --- | --- |
| `from` | Sender's 64-character hexadecimal public key. |
| `signal` | Base64url-encoded JSON serialization of an `RTCSessionDescription`. |
| `candidates` | An array of serialized ICE candidates; it can be empty when candidates are sent as separate events. |
| `bool` | `true` for the offer and `false` for the answer. The `op` tag, not this field, identifies the operation. |
| `label` | WebRTC data-channel label; defaults to `nostr`. |

```json
{
  "kind": 21600,
  "pubkey": "<responder pubkey>",
  "tags": [
    ["p", "<requester pubkey>"],
    ["e", "<connect event id>"],
    ["op", "offer"]
  ],
  "content": "{\"from\":\"<responder pubkey>\",\"signal\":\"<base64url JSON RTCSessionDescription>\",\"candidates\":[],\"bool\":true,\"label\":\"nostr\"}",
  "created_at": 1796342401
}
```

The answer uses the same payload shape, with `op` set to `answer` and
`bool` field set to `false`. The outer event content is JSON; the `signal`
field is separately base64url encoded. Receivers MUST decode the JSON payload
and MUST NOT treat the `signal` field as plain SDP text.

The content of a `candidate` event SHOULD be a JSON-serialized
`RTCIceCandidate` object. Implementations also accept a raw string candidate for
compatibility. Candidates can arrive before the corresponding offer or answer;
receivers SHOULD buffer them until a peer connection can accept them.

```json
{
  "kind": 21600,
  "pubkey": "<sender pubkey>",
  "tags": [
    ["p", "<recipient pubkey>"],
    ["e", "<connect event id>"],
    ["op", "candidate"]
  ],
  "content": "{\"candidate\":\"candidate:...\",\"sdpMid\":\"0\",\"sdpMLineIndex\":0}",
  "created_at": 1796342402
}
```

## Session handling

The connect event id is the session id. Every offer, answer, and candidate
belonging to that attempt MUST reference it in an `e` tag. The pong's `e` tag
is a reference to its ping, not a WebRTC session id.

If both peers initiate a connection at the same time, implementations SHOULD
use a deterministic tie-break to avoid creating competing peer connections.
Implementations compare the peers' lowercase hexadecimal public keys: the peer with the
lexicographically smaller key keeps its outgoing attempt, and the other peer
abandons its outgoing attempt and responds to the incoming request.

After ICE negotiation succeeds, the peers communicate directly over the
WebRTC data channel. Relays are no longer part of the data path. Retries,
connection timeouts, data-channel application protocols, and torrent transfer
are outside this signaling format.

## Relay subscriptions

Peers receiving signaling events SHOULD subscribe on the relays they use for
signaling with a filter equivalent to:

```json
["REQ", "<subscription id>", {
  "kinds": [21600],
  "#p": ["<local pubkey>"]
}]
```

A requester SHOULD publish to at least one relay where the intended responder
has an active subscription. Relay discovery and selection are not defined by
this NIP.

## Privacy and security

NIP-01 event signatures bind each message to its author, but do not provide
confidentiality. Relays and other parties able to read an event may see its
offer, answer, candidate data, and network information. Applications requiring
confidential signaling SHOULD encrypt event content for the recipient using an
appropriate Nostr encryption scheme. Encryption is not defined by this NIP,
however it is recommended to use the recipient's public key and the sender's 
private key to derive a shared secret for symmetric encryption.
