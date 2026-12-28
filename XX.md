NIP-XX
======

Author Archival Relay List
--------------------------

`draft` `optional`

Defines a replaceable event using `kind:10014` *(tentative)* to allow a user to optionally advertise one or more public archival relays that retain their complete historical signed events.

## Motivation

In Nostr's outbox model ([NIP-65](65.md)), `kind:10002` keeps write and read relay lists small (2–4 relays each) for low-latency live publishing and mention routing. Over time, users change relays and many general-purpose public relays prune older events to bound storage. When a reader searches an author's long-term history or scrolls past recent weeks, querying only active outbox relays frequently yields incomplete results.

Earlier discussions (such as adding archive markers inside `kind:10002`) highlighted why archival discovery belongs outside existing relay lists:

- **[NIP-65](65.md) Outbox/Inbox Relays (`kind:10002`):** Must stay small and high-availability for live publishing and mention delivery. Mixing archival nodes or historical relays into `kind:10002` bloats everyday fanout and forces clients to partition time ranges across outbox relays.
- **[NIP-51](51.md) Search Relays (`kind:10007`):** Represents a *reader's* preferred [NIP-50](50.md) full-text search indexers across the network. Personal or dedicated archival relays (e.g., `strfry`, `nostr-rs-relay`, Citrine, personal archive mirrors) typically store full author history via standard `authors` + `until`/`since` pagination or [NIP-77](77.md) Negentropy sync, and do not implement NIP-50.
- **[NIP-37](37.md) Private Event Relays (`kind:10013`):** Encrypted private storage relays for drafts and private user state accessible only to the author. An archival relay in `kind:10014` is explicitly intended for *public* read-on-demand history retrieval by others.

Separating archival discovery into an opt-in `kind:10014` list keeps live outbox routing fast while giving clients a direct historical pointer when deep history is actually requested.

## Specification

An author MAY publish a replaceable event of `kind:10014` containing `"relay"` tags specifying public `wss://` archival relay URLs:

```json
{
  "pubkey": "<pub-key>",
  "created_at": 1796578000,
  "kind": 10014,
  "tags": [
    ["relay", "wss://archive.example.com"],
    ["relay", "wss://history.example.org"]
  ],
  "content": "",
  "id": "<event-id>",
  "sig": "<sig>"
}
```

- **Kind:** `10014` (NIP-01 replaceable event; latest `created_at` supersedes older versions).
- **Tags:** One or more `["relay", "<wss-url>"]` tags using valid public `wss://` relay URLs. Clients SHOULD ignore unknown tags or non-`wss://` / malformed URLs.
- **Content:** Empty string `""`.
- **Size recommendation:** Authors SHOULD keep `kind:10014` compact (typically 1–3 archival relays).

## Client Behavior

### Publishing (Strictly Opt-In)

- Clients MUST NOT automatically publish a `kind:10014` event on behalf of a user, and MUST NOT publish local, private, or LAN archival relays (e.g., `ws://127.0.0.1`, `ws://192.168.x.x`, `ws://umbrel.local`) that are configured solely for the user's own device backups.
- Publishing `kind:10014` is an explicit, opt-in action for users who maintain or use a publicly reachable archival relay and want other clients to discover their older public notes.
- When publishing or updating `kind:10014`, clients SHOULD spread the event to the author's [NIP-65](65.md) write relays and well-known public relay-list indexers alongside `kind:10002`.
- Authors wishing to stop advertising archival relays SHOULD replace `kind:10014` with an empty `tags` array (`"tags": []`) and/or publish a [NIP-09](09.md) deletion event.

### Reading (On-Demand History Discovery)

- Clients SHOULD NOT query `kind:10014` relays during routine live home-feed subscriptions.
- Clients SHOULD fetch an author's `kind:10014` event and query the listed archival relays **on demand**, such as when:
  - Running a deep author archive scan or historical timeline search.
  - Paginating older profile notes past the retention window of the author's `kind:10002` write relays.
  - Performing user-initiated event backup or [NIP-77](77.md) history sync.
- Readers SHOULD retrieve historical notes using standard [NIP-01](01.md) `authors` filters paginated with `until` / `since` (or [NIP-77](77.md) Negentropy if advertised in the relay's [NIP-11](11.md) document), without requiring [NIP-50](50.md) full-text search support on the archival relay.
- Readers MUST verify every returned event's cryptographic signature and confirm `event.pubkey` matches the requested author (unless explicitly resolving reposted inner events where inner authorship is also verified).
- Clients offering strict relay-only privacy modes MUST respect the user's configuration and skip third-party `kind:10014` lookups when third-party outbox/archive connections are disabled.

## Relay Behavior

No relay protocol changes are required. `kind:10014` is a standard [NIP-01](01.md) replaceable event (`10000 <= kind < 20000`).

## Security & Privacy Considerations

- **SSRF & LAN Probing Prevention:** Remote `kind:10014` events are untrusted user-supplied data. Clients MUST reject any URL that does not use `wss://` or that resolves syntactically to loopback, RFC1918 private LAN, link-local, carrier-grade NAT (`100.64.0.0/10`), `.local`, single-label intranet hostnames, or non-global IPv6 addresses before opening any WebSocket connection.
- **Home IP Leakage Prevention:** Clients that support a local-only personal archival relay configuration (for private self-backups) MUST keep local relay settings isolated in local client preferences and MUST NEVER expose them in a public `kind:10014` event.
- **Resource & Connection Caps:** Readers SHOULD bound archival lookups per query (e.g., querying at most 2–3 relays from `kind:10014`) to avoid connection exhaustion from oversized or spammy relay lists.
- **Deletion & Vanish Caveats:** Authors using [NIP-09](09.md) deletions or [NIP-62](62.md) vanish requests should note that third-party archival relays retain historical events independently and may or may not process retrospective deletions.

## Reference Implementations

- Fire Wisp Web (`https://firewisp.de`)
- Fire Wisp Android (`https://github.com/mptfire/wisp`)
