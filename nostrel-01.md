# Nostrel-01: Nostr-Native Git Deployment & Immutable Hosting Protocol

`draft` `optional` `version: 1.0.0`

## Abstract

This specification defines a Nostr-native control plane for continuous deployment and immutable application hosting driven by NIP-34 Git repositories (`ngit` / GRASP-01). It introduces four event kinds—Build Receipts (`kind:9501`), Ephemeral Build Logs (`kind:25001`), Addressable Route Pointers (`kind:35001`), and NIP-44 Encrypted Environment Configurations (`kind:35002`)—along with a Two-Zone NIP-42 relay authentication model, two-path Git push authorization, and NIP-40 automatic expiration for ephemeral preview environments.

Deployments, pull-request previews, atomic rollbacks, and teardowns operate purely through signed Nostr events and content-addressed artifacts (`blossom://` and digest-pinned `oci://`), eliminating centralized Git OAuth, HTTP webhook receivers, and mutable deployment tags.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

---

## 0. License

This specification is dedicated to the public domain under the Unlicense
(https://unlicense.org/). Implementations MAY copy, modify, and redistribute it freely.

## 1. Architecture & Roles

A Nostrel deployment node (control plane + relay + builder + edge reconciler, or distributed workers sharing a relay) coordinates four cryptographic roles:

| Role | Keypair | Capabilities |
|---|---|---|
| **Tenant / Repo Owner** | `npub_owner` | Publishes NIP-34 `kind:30617` announcements, `kind:30618` repository state, PR/status events, and NIP-44 `kind:35002` env configs. |
| **Co-Maintainer** | `npub_maintainer` | Listed in a repository's `kind:30617` `maintainers` tag. Authorized to push PRs (`1618`/`1619`), status updates (`1630`–`1633`), and state updates for that repository. |
| **Builder** | `npub_builder` | Executes isolated builds, decrypts `kind:35002` secrets, streams ephemeral `kind:25001` logs, signs immutable `kind:9501` receipts, and publishes `env=preview` `kind:35001` route pointers. |
| **Operator** | `npub_operator` | Authorizes and signs `env=production` `kind:35001` route pointers (promotions and rollbacks) and manages host policy. |

### Split-Authority Invariant

Implementations MUST enforce strict key separation between `npub_builder` and `npub_operator`:

1. `npub_builder` MUST be permitted to sign `kind:9501`, `kind:25001`, and `kind:35001` events where `env` is `preview`.
2. `npub_builder` MUST NOT be permitted to publish or modify `kind:35001` events where `env` is `production`.
3. Only `npub_operator` keys MAY sign `env=production` `kind:35001` events. Operators SHOULD keep `nsec_operator` off build hosts (e.g., signing promotions locally or via NIP-46), except when explicitly enabling single-node automated production promotion.

---

## 2. Event Kinds Overview

| Kind | Category | Zone | Name | Role |
|---|---|---|---|---|
| `1617` | Regular (NIP-34) | Zone A | Patch | Accepted on relay; MUST NOT trigger builds. |
| `1618` | Regular (NIP-34) | Zone A | Pull Request | Triggers preview build keyed by root PR ID (`pr-<8-hex>`). |
| `1619` | Regular (NIP-34) | Zone A | Pull Request Update | Re-triggers preview build keyed by the root `1618` PR ID. |
| `1621` | Regular (NIP-34) | Zone A | Issue | Accepted on relay; MUST NOT trigger builds. |
| `1630` | Regular (NIP-34) | Zone A | Status: Open | Logged; optional reopen handling. |
| `1631` | Regular (NIP-34) | Zone A | Status: Merged | Triggers immediate teardown of the referenced PR preview. |
| `1632` | Regular (NIP-34) | Zone A | Status: Closed | Triggers immediate teardown of the referenced PR preview. |
| `1633` | Regular (NIP-34) | Zone A | Status: Draft | Accepted on relay; MUST NOT trigger builds. |
| `30617` | Addressable (NIP-34) | Zone A | Repository Announcement | Declares `d`, `clone`, `relays`, and `maintainers`. |
| `30618` | Addressable (NIP-34) | Zone A | Repository State | Diffing branch refs triggers builds on create/move and teardowns on deletion. |
| `9501` | Regular (Immutable) | Zone B | Build Receipt | Signed cryptographic record of a build outcome and artifact URI. |
| `25001` | Ephemeral | Zone B | Live Build Logs | Real-time secret-scrubbed stdout/stderr stream; never stored. |
| `35001` | Addressable | Zone B | Route Pointer | Maps `<project>:<env_slug>` to a live domain, runtime, and pinned artifact. |
| `35002` | Addressable | Zone B | Env Config | NIP-44 encrypted environment variables scoped to `<project>:<env_scope>`. |

---

## 3. Two-Zone Relay Policy (NIP-42)

Standard GRASP-01 Git clients (such as `ngit`) query and publish signed NIP-34 events without responding to NIP-42 `AUTH` challenges on non-private GRASP relays. Because NIP-34 events are already Schnorr-signed by their authors, a Nostrel relay separates access into two policy zones:

| Zone | Kinds | `REQ` (Read) Policy | `EVENT` (Write) Policy |
|---|---|---|---|
| **Zone A (GRASP / NIP-34)** | `1617–1621`, `1630–1633`, `30617`, `30618` | Allowed **without** NIP-42 **only** when `filter.kinds` is non-empty and every requested kind is in Zone A. | Allowed **without** NIP-42. Relay MUST verify `id` + Schnorr signature and authorize `evt.pubkey` as an operator, active tenant, or listed maintainer of the target `kind:30617` repo. |
| **Zone B (Control Plane)** | `9501`, `25001`, `35001`, `35002`, mixed filters, or wildcard `REQ` | **Strict NIP-42 REQUIRED.** Reject unauthenticated `REQ` with `auth-required:` and issue an `AUTH` challenge. Authenticated pubkey MUST be operator, builder, or active tenant. | **Strict NIP-42 REQUIRED.** `evt.pubkey` MUST equal the NIP-42 authenticated pubkey, and split-authority kind rules MUST pass. |

### Normative Two-Zone Rules

1. **No Wildcard Leak:** A `REQ` filter with an empty or omitted `kinds` array (`{}`), or a filter mixing Zone A and Zone B kinds (e.g., `[30617, 35001]`), MUST be classified as Zone B and rejected with `auth-required:` unless the connection has completed NIP-42 authentication.
2. **Authenticated Consistency on Zone A:** If a client *has* completed NIP-42 authentication on a WebSocket connection and subsequently submits a Zone A `EVENT`, the relay MUST reject the event if `evt.pubkey` does not match the authenticated pubkey.
3. **Internal Publishes:** Events injected internally by host subsystems (such as the builder or sweeper) MAY bypass WebSocket NIP-42 authentication, but MUST still undergo full kind, signature, split-authority, and tag validation against `evt.pubkey`.
4. **Agent Parity (MUST):** Every management action exposed by a Nostrel
   implementation's web dashboard MUST also be expressible as a signed Nostr event or an
   authenticated (NIP-98) HTTP call, so AI agents and CLI tools have full parity with
   browser users. A Nostrel implementation MUST NOT gate any deployment, billing, or
   status operation behind a browser-only flow.
5. **NIP-11 Advertisement:** A relay supporting GRASP-01 Git hosting SHOULD advertise `"supported_grasps": ["GRASP-01"]` in its NIP-11 relay information document.

---

## 4. Two-Path Git Push Authorization (GRASP-01 + NIP-98)

When serving Smart HTTP Git endpoints at `/<owner>/<repo>.git/*` (where `<owner>` accepts either 64-char hex pubkey or `npub1...` bech32):

* **`git-upload-pack` (Clone / Fetch):** Public-read by default, matching GRASP-01 discovery semantics. Tenants requiring private source code SHOULD host repositories on an isolated GRASP-08 private mirror rather than a public GRASP-01 endpoint.
* **`git-receive-pack` (Push):** Servers MUST branch strictly on the presence of the HTTP `Authorization` header:

### Path 1: Explicit HTTP Authentication (NIP-98)
If an HTTP `Authorization` header is present (`Nostr <base64(kind:27235)>` or `Basic` carrying a NIP-98 token), the server MUST validate the NIP-98 signature, `u` tag, `method` tag, timestamp window, active entitlement, and repository owner/maintainer authorization. If validation fails, the server MUST return `401 Unauthorized` and MUST NOT fall back to Path 2.

### Path 2: Unauthenticated GRASP-01 Push + `pre-receive` Verification
If no `Authorization` header is present and GRASP-01 fallback is enabled:

1. **HTTP Pre-Flight Gate:** Before spawning `git-receive-pack`, the server MUST verify:
   * The repository `<owner>` is an operator or holds an active entitlement.
   * A stored `kind:30617` announcement for `30617:<owner_hex>:<repo>` exists on the relay and lists this server's hostname in its `clone` or `relays` tags.
   * Request size does not exceed a configured hard pack cap (RECOMMENDED default: 50 MiB, enforced both at HTTP `MaxBytesReader` and Git `receive.maxInputSize`).
   * Concurrent unauthenticated uploads remain within a bounded semaphore.
2. **Git `pre-receive` Hook Verification:** Before accepting any ref update out of Git's receive quarantine, `hooks/pre-receive` MUST validate every `<old_sha> <new_sha> <ref>` line against signed events persisted in the relay:
   * `refs/heads/*` and `refs/tags/*`: MUST match the exact 40-char commit SHA in the latest signed `kind:30618` event authored by the owner or a listed maintainer. Deletion (`new_sha == 0000...0000`) is permitted ONLY if the ref is absent from the latest `kind:30618`.
   * `refs/nostr/<64-hex-event-id>`: MUST match the `c` tag commit SHA of a verified `kind:1618` or `kind:1619` event targeting `30617:<owner_hex>:<repo>` authored by the owner or a listed maintainer. Deletion of `refs/nostr/*` via unauthenticated push MUST be rejected.
   * All other ref namespaces MUST be rejected.
   * On any rejection, `pre-receive` exits non-zero and Git discards the quarantined packfile cleanly.

### Ordering Note (`kind:30618` vs. `git-receive-pack`)
Under GRASP-01, clients typically publish `kind:30618` *before* uploading the Git packfile so `pre-receive` can authorize the refs. Because `kind:30618` immediately dispatches a build job, builders cloning from a trusted local GRASP host SHOULD implement a bounded retry loop verifying `FETCH_HEAD == commit_sha` (to handle lazy bare-repo initialization, quarantine upload lag, and stale branch-ref reads) before failing the build.

---

## 5. Event Specifications

### 5.1 Build Trigger Semantics (NIP-34)

* **`kind:30618` (Repository State):** Dispatchers maintain the last seen `refs/heads/<branch> -> <40-hex-sha>` map per repository (seeded from storage on startup).
  * Created or moved branch ref -> enqueue build deduplicated by `(repo_coord, ref, commit_sha)`.
  * Unchanged SHA -> ignore.
  * Removed branch ref -> enqueue teardown for that branch preview (production branch MUST NOT be auto-torn down via branch cleanup).
* **`kind:1618` (PR Root):** Enqueues preview build keyed by `pr-<event_id[0:8]>` using the `a` tag (repo coordinate) and `c` tag (40-char commit SHA).
* **`kind:1619` (PR Update):** Re-triggers the same preview environment keyed by its root `kind:1618` ID (`E` or root `e` tag), ensuring `1618`, `1619`, `1631`, and `1632` all resolve to the same `d` tag and preview domain.
* **`kind:1631` / `kind:1632` (Merged / Closed):** Enqueues immediate teardown for `pr-<root_pr_id[0:8]>`.
* **Authorization Gate:** Before cloning or building, the runner MUST verify that the triggering event's `pubkey` is either the repository owner or listed in the repository's `kind:30617` `maintainers` tag.

---

### 5.2 `kind:9501` — Build Receipt (Regular, Immutable)

Signed by `npub_builder` (or `npub_operator`) upon build completion or validation failure. Receipts are immutable; historical receipts enable verifiable audits and instant rollbacks.

#### Required Tags
* `["a", "30617:<owner_hex>:<repo_d>"]` — Target NIP-34 repository coordinate.
* `["e", "<trigger_event_id>"]` — Triggering `kind:30618`, `1618`, or `1619` event ID.
* `["commit", "<40-hex-sha>"]` — Exact Git commit SHA verified at `HEAD`.
* `["ref", "<ref>"]` — Branch ref (`refs/heads/main`) or PR key (`pr-<8-hex>`).
* `["status", "success" | "failed"]` — Build outcome.
* `["duration", "<seconds>"]` — Elapsed wall-clock build time in integer seconds.

#### Conditional & Optional Tags
* `["runtime", "static" | "container"]` — REQUIRED when `status` is `success`.
* `["artifact", "<uri>"]` — REQUIRED when `status` is `success`. MUST be content-addressed:
  * Static: `blossom://<64-hex-sha256>` (deterministic tree hash of the output bundle).
  * Container: `oci://<registry_or_localhost>/<repo>@sha256:<64-hex-digest>` (immutable digest; mutable tags like `:latest` are FORBIDDEN).
* `["log", "blossom://<64-hex-sha256>"]` — OPTIONAL archived secret-scrubbed build log.

#### Content
* Empty string `""` on `success`.
* Concise machine-prefixed error summary (e.g., `ERR_MANIFEST_POLICY: container runtime requires Compute tier`) on `failed`.

#### Example (`kind:9501`)
```json
{
  "kind": 9501,
  "pubkey": "<builder_hex>",
  "created_at": 1798780800,
  "tags": [
    ["a", "30617:<owner_hex>:game1"],
    ["e", "<trigger_30618_id>"],
    ["commit", "1111111111111111111111111111111111111111"],
    ["ref", "refs/heads/main"],
    ["status", "success"],
    ["duration", "14"],
    ["runtime", "static"],
    ["artifact", "blossom://e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"],
    ["log", "blossom://a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2"]
  ],
  "content": ""
}
```

---

### 5.3 `kind:25001` — Live Build Logs (Ephemeral)

Signed by `npub_builder` and broadcast in real time during active builds. Relays MUST NOT persist `kind:25001` events to storage.

* **Tags:** `a` (repo coord), `e` (trigger event ID), `commit` (40-char SHA), `seq` (1-based monotonic chunk counter).
* **Content:** Plaintext UTF-8 stdout/stderr chunk (RECOMMENDED batching: 500 ms or 8 KiB).
* **Secret Scrubbing:** Builders MUST scrub all decrypted `kind:35002` values (length 4+ bytes) from stdout/stderr, replacing occurrences with `[REDACTED]` before emitting `kind:25001` or archiving logs to Blossom.

---

### 5.4 `kind:35001` — Route Pointer (Addressable)

Declares the desired live routing state for a project environment. Edge reconcilers subscribe to `kind:35001` (and replay stored `kind:35001` events on boot) to converge reverse-proxy routes and container runtimes.

#### `d` Tag Convention (`<project>:<env_slug>`)
* Production pointers MUST use the reserved slug `prod`: `["d", "<project>:prod"]`.
* Preview pointers MUST use `["d", "<project>:<env_slug>"]` where `<env_slug>` is sanitized to lowercase DNS-safe characters (`[a-z0-9-]`, max 24 chars, no `--`).
* **Collision Guard:** If a repository's non-production branch is literally named `prod`, the builder MUST remap `<env_slug>` to `br-prod` so no preview can collide with `<project>:prod`.

#### Subdomain & Origin Isolation Convention
* Production default domain: `<project>.<app_root>`
* Preview domain (single-level wildcard-compatible): `<project>--<env_slug>.<app_root>`
* Project slugs MUST NOT contain double hyphens (`--`).
* Production deployments SHOULD host `<app_root>` on a separate registrable domain (eTLD+1) from the control plane/relay so tenant JavaScript cannot share cookies or origin scope with control-plane endpoints.

#### Required & Optional Tags
* `["d", "<project>:<env_slug>"]` — REQUIRED.
* `["state", "active" | "deleted"]` — REQUIRED.
* `["env", "production" | "preview"]` — REQUIRED (defaults to `production` if omitted by legacy clients; relays MUST enforce operator authority whenever `env` is `production` or omitted).
* `["domain", "<fqdn>"]` — REQUIRED primary lowercase hostname. Additional verified custom domains MAY be attached via repeated `domain` tags.
* **Required when `state == "active"`:**
  * `["e", "<kind_9501_id>"]` — References the immutable Build Receipt.
  * `["runtime", "static" | "container"]`
  * `["artifact", "blossom://<64-hex>" | "oci://<ref>@sha256:<64-hex>"]`
* **Container runtime tags (when `runtime == "container"` and `state == "active"`):**
  * `["port", "<1024..65535>"]` — REQUIRED internal container listening port.
  * `["healthcheck", "<path>"]` — REQUIRED root-relative HTTP health endpoint (e.g., `/healthz`).
  * `["volume_mount", "<abs_path>"]` — OPTIONAL isolated data mount path. Previews MUST receive ephemeral volumes destroyed on teardown and MUST NEVER mount production volumes.
* **Optional Config Tag:**
  * `["config", "35002:<owner_hex>:<project>:<env_scope>"]` — References NIP-44 encrypted runtime env vars (`<env_scope>` is `prod` or `preview`).
* **Mandatory Preview Expiration (NIP-40):**
  * When `env == "preview"` and `state == "active"`, the event MUST include `["expiration", "<future_unix_timestamp>"]`. Relays MUST reject active preview pointers missing a future NIP-40 `expiration` tag.

#### Example: Active Container Production Route (`kind:35001`)
```json
{
  "kind": 35001,
  "pubkey": "<operator_hex>",
  "created_at": 1798780860,
  "tags": [
    ["d", "api1:prod"],
    ["state", "active"],
    ["env", "production"],
    ["domain", "api1.nostrel.example.com"],
    ["e", "<kind_9501_receipt_id>"],
    ["runtime", "container"],
    ["artifact", "oci://localhost/nostrel/api1@sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"],
    ["port", "8080"],
    ["healthcheck", "/healthz"],
    ["volume_mount", "/data"],
    ["config", "35002:<owner_hex>:api1:prod"]
  ],
  "content": ""
}
```

#### Rollback, Tombstone & NIP-40 Expiration Semantics
* **Instant Rollback:** Re-publish `kind:35001` with the same `d` tag (`<project>:prod`), a strictly newer `created_at`, and `e` + `artifact` pointing to a prior immutable `kind:9501` receipt.
* **Zero-Downtime Container Cutover:** Reconcilers MUST start the new container, probe `http://127.0.0.1:<ephemeral_port><healthcheck>` until HTTP 2xx–3xx succeeds, atomically swap the edge proxy upstream, and only then drain and remove the previous container. If the healthcheck fails or times out, the reconciler MUST remove the unhealthy container and leave the live route untouched.
* **Explicit Teardown:** Re-publish `kind:35001` with `["state", "deleted"]`. Reconcilers MUST remove the edge route, stop/remove any running container, and purge preview volumes.
* **NIP-40 Expiration Sweep:** Relays and reconcilers MUST run an expiration manager (e.g., every 20–60 s) that deletes expired preview `kind:35001` events and invokes full teardown (edge route + container + preview volume), guaranteeing cleanup even if PR close events are missed or the host reboots. On boot recovery, expired `kind:35001` events MUST NOT be resurrected.

---

### 5.5 `kind:35002` — Encrypted Environment Configuration (Addressable)

Stores project build-time and runtime secrets encrypted end-to-end to `npub_builder` using **NIP-44**.

#### Tags
* `["d", "<project>:<env_scope>"]` — REQUIRED, where `<env_scope>` is `prod` or `preview`. Parsers resolving `35002:<author_hex>:<d_tag>` MUST split on at most 3 colon segments (`SplitN(":", 3)`) so colons inside `<d_tag>` are preserved.
* `["p", "<builder_hex>"]` — REQUIRED recipient pubkey matching the builder/reconciler key.
* `["expiration", "<unix_timestamp>"]` — OPTIONAL NIP-40 expiration.

#### Content & Decryption Rules
* `content` MUST be a **NIP-44** (`nip44_v2`) ciphertext encrypting a flat UTF-8 JSON object (`map[string]string`), capped at 32 KiB plaintext / 64 KiB ciphertext.
* Decryptors MUST reject legacy NIP-04 ciphertexts (containing `?iv=`), mismatched `p` tags, invalid signatures, expired NIP-40 configs, and payloads exceeding 100 keys or 8 KiB per value.
* **Scope Isolation:** `35002:<owner_hex>:<project>:prod` MUST ONLY be resolved for production builds/containers. Preview environments MUST ONLY resolve `35002:<owner_hex>:<project>:preview`.
* **Injection & Key Safety:** Keys MUST match `^[A-Z_][A-Z0-9_]{0,63}$`. Decryptors MUST reject `NOSTREL_*` keys, runtime/linker hijack variables (`PATH`, `HOME`, `USER`, `SHELL`, `IFS`, `ENV`, `BASH_ENV`, `LD_PRELOAD`, `LD_LIBRARY_PATH`, `LD_AUDIT`, `GCONV_PATH`, `NODE_OPTIONS`, `PYTHONPATH`, `PYTHONSTARTUP`, `RUBYOPT`, `PERL5OPT`, `GIT_SSH_COMMAND`, `GIT_EXEC_PATH`, `GIT_TEMPLATE_DIR`, `GIT_CONFIG_GLOBAL`), and any value containing NUL (`\x00`), CR (`\r`), or LF (`\n`).
* **Runtime Secret Delivery:** Builders and reconcilers MUST pass decrypted secrets via a mode `0600` `--env-file` stored on `tmpfs` (never CLI `-e` flags visible in `/proc/<pid>/cmdline`), delete the file immediately after container creation, and sweep stale files on startup.

---

## 6. Deterministic Artifact Formats & Repository Manifest

### 6.1 Deterministic Static Tree Hash (`blossom://<sha256>`)
To guarantee reproducible static artifact addressing:

1. Walk `build.output_dir`, verifying no symlink escapes `output_dir` and enforcing host file-count and total-byte caps.
2. Sort all regular files lexicographically by POSIX relative path (`/` separators).
3. Stream `<rel_path>\x00<byte_size>\x00<raw_file_bytes>` for each file into SHA-256 to compute `<tree_sha256>`.
4. Stage immutable files atomically at `<releases_dir>/<tree_sha256>/` alongside an optional `.nostrel-route.json` sidecar capturing validated SPA fallback, redirect, and response header rules.

### 6.2 Repository Manifest (`nostrel.json`)
Repositories MUST place a regular, non-symlink `nostrel.json` (max 32 KiB, `version: 1`) at the repository root declaring `project`, `runtime` (`static` or `container`), `production_branch`, `previews`, `build`, and either `static` or `container` configuration. Absence or policy violation MUST emit a failed `kind:9501` receipt without modifying any live route.

---

## 7. Relationship to NIP-5A (nsites)

Nostrel and NIP-5A (nsites) solve different layers and are complementary rather than competing:

| Dimension | NIP-5A (nsites) | Nostrel-01 |
|---|---|---|
| Deployed artifact | Pre-built static files uploaded via CLI / external CI | Source pushed via NIP-34 `git push` (`ngit` / GRASP-01) |
| Build pipeline | None (build happens outside the protocol) | Isolated builder with `kind:9501` receipts and `kind:25001` logs |
| Compute | Static only | Static + digest-pinned OCI containers with healthchecked cutovers |
| Secrets | None | NIP-44 `kind:35002` env configs, `prod`/`preview` isolated |
| Previews & cleanup | Manual named sites / snapshots | Automatic `kind:1618`/`1619` previews with mandatory NIP-40 expiry |
| Censorship resistance | Strong: any stateless NIP-5A gateway can serve the manifest | Hosted PaaS node (static artifacts mirrored to Blossom) |

Relays and clients MAY support both. A Nostrel implementation MAY optionally emit a NIP-5A
named-site manifest (`kind:35128`) for static builds so the same deployment is also served
through public NIP-5A gateways — an OPTIONAL bridge, not a requirement of Nostrel-01.

---

## 8. Security Considerations

1. **SSRF Prevention on `kind:30617` `clone` URLs:** Builders MUST reject `file://`, `ext://`, URL userinfo, untrusted `http://`, HTTP redirects (`http.followRedirects=false`), Git hooks (`core.hooksPath=/dev/null`), submodules (`submodule.recurse=false`), and any hostname resolving to loopback, RFC1918, CGNAT (`100.64.0.0/10`), link-local/cloud metadata (`169.254.0.0/16`), unspecified, or multicast IP ranges (unless explicitly allowlisted in host `trusted_grasp_hosts`). Hosts SHOULD pair application-layer DNS checks with kernel-level `nftables` egress blocking to neutralize DNS rebinding.
2. **Container & Build Isolation:** Builds and runtime containers MUST run rootless with `--cap-drop=ALL`, `--security-opt=no-new-privileges:true`, `--pids-limit`, hard cgroup v2 `--memory` / `--cpus` / timeout caps, and disabled container-to-host loopback bridging (`allow_host_loopback=false`).
3. **Edge Proxy Route Isolation:** Reconcilers patching a shared reverse proxy (e.g., Caddy Admin API) MUST restrict dynamic writes to a dedicated tenant subroute (e.g., `/id/nostrel-tenants/...`) so tenant deploys can never overwrite control-plane relay, billing, or fallback routes.
4. **Shared-Origin Mitigations:** Static manifest headers MUST block `Set-Cookie`, `Host`, `Location`, `Transfer-Encoding`, `Content-Length`, CRLF sequences, and tenant-supplied `Strict-Transport-Security` on shared host suffixes.
5. **Receive-Only Payment Integration (Non-Normative):** Paid deployments integrating NIP-47 (Nostr Wallet Connect) SHOULD use strictly receive-only connections (`make_invoice` and `lookup_invoice`), auditing the wallet's `kind:13194` info event at startup to refuse any URI advertising spend methods (`pay_invoice`, `pay_keysend`, `multi_pay_invoice`).

---

## 9. Reference Implementation

* **`nostreld` (`v0.1.0`)**: Single-binary Go implementation (`fiatjaf.com/nostr/khatru` + BoltDB + rootless Podman + Caddy 2.11 Admin API + embedded GRASP-01 Smart HTTP + NIP-44 `kind:35002` + receive-only NIP-47 billing).
