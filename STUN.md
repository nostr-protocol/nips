# NIP-STUN: Relay-Advertised STUN Services

**Status:** Draft  
**Category:** Relay  
**Required:** Optional  
**Depends on:** [NIP-11](11.md), [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489), [RFC 7064](https://www.rfc-editor.org/rfc/rfc7064), [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445)

## Abstract

This NIP defines an optional way for a Nostr relay to advertise a STUN service that can be used by WebRTC ICE agents. The service runs independently of the relay's Nostr WebSocket endpoint and speaks standard STUN over UDP. Nostr remains available for exchanging application signaling; this NIP does not define signaling messages or a media relay.

## Motivation

Applications can use Nostr to exchange WebRTC offers, answers, and ICE candidates. To gather server-reflexive candidates, an ICE agent also needs a STUN server address. A relay operator may choose to offer that service alongside the relay and publish its address in the relay's NIP-11 information document.

The STUN service is independent from the WebSocket service: it may use a different hostname, address, or port. STUN provides address discovery for ICE; it does not guarantee a direct connection or relay packets between peers. ICE connectivity checks determine whether candidate pairs work. Deployments that require packet relaying need TURN, which is outside this NIP.

## Relay advertisement

A relay that offers STUN **MAY** include a top-level `stun` object in its NIP-11 document:

```json
{
  "name": "Example Relay",
  "supported_nips": [1, 11],
  "stun": {
    "urls": [
      "stun:relay.example.com:3478"
    ]
  }
}
```

The `stun` object has one required property:

- **`urls`**: a non-empty array of STUN URIs, each identifying a service that accepts STUN Binding requests over UDP.

Each URL **MUST** use the `stun:` URI scheme defined by RFC 7064. It **MUST NOT** use `stuns:`, which identifies STUN over TLS or DTLS rather than the UDP service specified here. If a port is omitted, the RFC 7064 default port (3478) applies. The URL host may differ from the host serving the relay's WebSocket endpoint.

A relay **MUST NOT** advertise a URL unless the corresponding UDP service is intended to be reachable at that address. The relay **SHOULD** remove or update the advertisement when the service is unavailable or its address changes.

The `stun` object is an extension to the NIP-11 JSON document. Existing NIP-11 behavior applies: clients that do not understand the field ignore it. A relay **MUST NOT** claim support for a numeric NIP identifier on the basis of this draft until an identifier is assigned and the relay implements that version.

## STUN service behavior

The service **MUST** implement the STUN protocol in RFC 8489 over UDP and support the unauthenticated Binding request/response transaction used for ICE server-reflexive candidate gathering. It **MUST** follow RFC 8489's message validation and response rules; this NIP defines no new STUN methods, attributes, credentials, or error codes.

The service **MUST** send responses to the source IP address and port of the request. For valid Binding requests, it **MUST** return the mapped source transport address using the response format required by RFC 8489. It **MUST NOT** answer arbitrary non-STUN datagrams as though they were STUN requests.

Since ICE Binding requests for server-reflexive candidate gathering are unauthenticated, the operator **SHOULD** apply rate and resource limits that mitigate abuse while allowing ordinary ICE gathering and retransmission behavior. The service **SHOULD** avoid responses larger than the request unless required by the protocol.

## Client behavior

A client that supports this NIP:

1. Retrieves the relay's NIP-11 document using the procedure in NIP-11.
2. If a valid `stun.urls` array is present, treats its entries as ICE STUN server URLs.
3. Supplies one or more advertised URLs to its WebRTC ICE implementation using that implementation's normal STUN-server configuration.
4. Performs ICE candidate gathering and connectivity checks according to RFC 8445 and the WebRTC API in use.

A client **MAY** combine these URLs with other configured or discovered STUN servers. It **SHOULD** handle a failed or timed-out advertised service as an unavailable ICE server and continue gathering with other configured servers or host candidates. A client **MUST NOT** interpret an advertised STUN URL as TURN service or as a guarantee of peer connectivity.

Example WebRTC configuration:

```javascript
const configuration = {
  iceServers: [
    { urls: ["stun:relay.example.com:3478"] }
  ]
};

const peerConnection = new RTCPeerConnection(configuration);
```

This NIP does not prescribe how applications exchange SDP or ICE candidates. They may use Nostr events or another signaling channel, subject to their own protocol and security requirements.

## Compatibility

NIP-11 allows additional fields and requires clients to ignore fields they do not understand. Accordingly:

- Relays without a STUN service omit `stun` and remain fully compatible.
- Relays with a service may advertise it without changing their Nostr WebSocket behavior.
- Clients that do not implement this NIP ignore `stun`.
- Clients that implement this NIP continue to work with relays that omit `stun`.

## Security and privacy considerations

A STUN request reveals the request's source IP address and port to the STUN operator. The service operator can correlate requests with other observations it controls. Clients should account for this when selecting a relay's advertised service.

ICE candidate gathering may expose server-reflexive addresses to the remote peer through the application's signaling channel. The privacy properties depend on the WebRTC implementation, ICE policy, and application signaling design; this NIP does not hide candidates or provide anonymity.

Unauthenticated Binding requests can be spoofed and may be used in reflection or resource-exhaustion attacks. Operators should validate packets, restrict response size, apply sensible rate limits, and monitor abuse. Implementations should follow the security considerations in RFC 8489 and RFC 8445.

STUN does not relay application data and cannot solve all NAT or firewall configurations. When direct ICE connectivity cannot be established, applications that require reliable connectivity may need a separately provisioned TURN service.

## References

- [NIP-11: Relay Information Document](11.md)
- [RFC 8489: Session Traversal Utilities for NAT (STUN)](https://www.rfc-editor.org/rfc/rfc8489)
- [RFC 7064: URI Scheme for the Session Traversal Utilities for NAT (STUN) Protocol](https://www.rfc-editor.org/rfc/rfc7064)
- [RFC 8445: Interactive Connectivity Establishment (ICE)](https://www.rfc-editor.org/rfc/rfc8445)
- [RFC 8656: Traversal Using Relays around NAT (TURN)](https://www.rfc-editor.org/rfc/rfc8656)
