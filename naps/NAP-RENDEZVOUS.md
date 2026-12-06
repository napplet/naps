NAP-RENDEZVOUS
==============

Cross-Shell Live Sessions and Rendezvous
----------------------------------------

`draft`

**NAP ID:** NAP-RENDEZVOUS
**Domain:** `rendezvous`
**Web binding ([NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)):** `window.napplet.rendezvous`; domain presence signals availability.

## Description

NAP-RENDEZVOUS provides one self-contained runtime capability for discovering, gating, admitting, and communicating inside shared live sessions across independent shells and devices. It serves any real-time multi-user napplet -- collaborative whiteboards, co-editors, music jams, watch parties, local file drops, study rooms, and multiplayer games -- without requiring napplets to stitch together separate transport, raw event-publishing, neighborhood, and directory domains.

The napplet declares what kind of live session it wants (protocol, access gate, identity posture, network privacy posture, pre-connection admission, and delivery semantics). The shell mediates user consent and enforces privacy and network policy. The runtime executes discovery, signaling, NAT traversal (LAN, FIPS mesh, or WebRTC STUN/TURN), and encrypted peer messaging using one mandatory cross-shell wire profile so two independent shells connect out of the box.

Local in-shell communication between napplets on the same runtime remains the concern of [NAP-INC](NAP-INC.md).

## API Surface

| Operation | Parameters | Result | Wire |
|-----------|------------|--------|------|
| `info` | none | `RendezvousInfo` | `rendezvous.info` / `rendezvous.info.result` |
| `host` | `request` (`HostRequest`) | `HostResult` | `rendezvous.host` / `rendezvous.host.result` |
| `update` | `sessionId` (`text`), `patch` (`ListingPatch`) | `SessionResult` | `rendezvous.update` / `rendezvous.update.result` |
| `list` | `query` (`ListQuery`) | `ListingPage` | `rendezvous.list` / `rendezvous.list.result` |
| `join` | `request` (`JoinRequest`) | `JoinResult` | `rendezvous.join` / `rendezvous.join.result` |
| `invite` | `sessionId` (`text`), optional `request` (`InviteRequest`) | `InviteResult` | `rendezvous.invite` / `rendezvous.invite.result` |
| `admit` | `sessionId` (`text`), `requestId` (`text`), `accept` (`boolean`) | `AdmitResult` | `rendezvous.admit` / `rendezvous.admit.result` |
| `send` | `sessionId` (`text`), `payload` (`any`), optional `to` (`text`) | none | `rendezvous.send` / `rendezvous.send.result` |
| `sendBytes` | `sessionId` (`text`), `bytes` (`RendezvousBytes`), optional `to` (`text`) | none | `rendezvous.sendBytes` / `rendezvous.sendBytes.result` |
| `close` | `sessionId` (`text`), optional `reason` (`text`) | none | `rendezvous.close` / `rendezvous.close.result` |
| `onEvent` | handler for `RendezvousEvent` | `Subscription` handle | `rendezvous.event` |

`onEvent` registers a local projection listener and sends no wire subscribe or unsubscribe message. Calling `close()` on the returned `Subscription` handle detaches only that listener.

### Schemas

#### Enums

| Name | Values |
|------|--------|
| `Feature` | `"discover"`, `"advertise"`, `"invite"`, `"admission"`, `"account-identity"`, `"relayed-privacy"`, `"bytes"`, `"unreliable"`, `"local-mesh"` |
| `Scope` | `"all"`, `"internet"`, `"local"` |
| `AccessKind` | `"unlisted"`, `"open"`, `"passphrase"`, `"network"`, `"invite"` |
| `NetworkGate` | `"follows"`, `"follows-of-follows"`, `"list"` |
| `IdentityMode` | `"ephemeral"`, `"account"` |
| `PrivacyPosture` | `"direct"`, `"relayed"` |
| `AdmissionMode` | `"auto"`, `"host"` |
| `SessionState` | `"connecting"`, `"open"`, `"closed"` |
| `ListingStatus` | `"open"`, `"full"`, `"closed"` |
| `PeerState` | `"joined"`, `"left"`, `"failed"` |
| `TransportClass` | `"local"`, `"mesh"`, `"direct"`, `"relayed"` |
| `FailureReason` | `"no peers"`, `"ice failed"`, `"signaling unavailable"`, `"policy denied"`, `"privacy unsupported"`, `"identity unavailable"`, `"rejected"`, `"timeout"`, `"full"`, `"unsupported"`, `"queue full"`, `"invalid request"` |

#### Scalar Formats

`RendezvousBytes`: `text` carrying canonical padded RFC 4648 base64 (standard alphabet, required `=` padding, zero pad bits, no whitespace, no data-URL prefix; `""` for empty bytes). Receivers MUST reject non-canonical encodings with `"invalid request"`.

#### Records

`RendezvousInfo` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `features` | yes | list of `Feature` | Capabilities this runtime supports. Napplets MUST check `features` before relying on optional behavior. |
| `maxPayloadBytes` | yes | integer | Maximum payload size in bytes for `send` (UTF-8 JSON) and `sendBytes` (decoded bytes). MUST be at least `16384`. |
| `maxRoomLength` | yes | integer | Maximum accepted room identifier length in UTF-8 characters. MUST be at least `64`. |
| `transports` | yes | list of `TransportClass` | Coarse transport classes available to this shell. Informational, not a guarantee for a specific peer pair. |

`AccessPolicy` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `kind` | yes | `AccessKind` | Controls discoverability and entry gate. |
| `room` | no | text | Caller-supplied room identifier (1..`maxRoomLength` UTF-8 chars, printable ASCII or hex). When omitted on `host`, the runtime mints a 64-hex random room identifier. Forbidden when `kind` is `"passphrase"` on advertised sessions (derived from passphrase instead). |
| `passphrase` | no | text | Required when `kind` is `"passphrase"` (1..256 UTF-8 chars). Consumed locally by the runtime to derive the room identifier via KDF; MUST NEVER be transmitted to relays or emitted in events. |
| `network` | no | `NetworkGate` | Required when `kind` is `"network"`. Implies `identity: "account"` and `admission: "host"`. |
| `listAddress` | no | text | Required when `network` is `"list"`. Canonical NIP-51 addressable coordinate (`"<kind>:<pubkey>:<d>"`). |

`DeliveryOptions` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `ordered` | no | boolean | Omitted means `true`. `false` permits out-of-order delivery. |
| `maxRetransmits` | no | integer | Omitted means reliable delivery. `0..65535` caps retransmissions (`0` means never retransmit). |

`SignalingHints` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `relays` | no | list of text | Advisory `wss://` signaling relay URLs (up to 8). Subject to shell policy; untrusted hints MUST NOT grant access to loopback, LAN, or private addresses. |

`ActiveSignaling` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `relays` | yes | list of text | Signaling relay URLs actually used by the runtime for this session (`[]` for purely local or mesh sessions). |

`HostRequest` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `protocol` | yes | text | Application session protocol label (1..128 UTF-8 chars, e.g. `"whiteboard/1"`). |
| `protocolAddress` | no | text | Optional Nostr addressable coordinate (`"<kind>:<pubkey>:<d>"`) defining the protocol for cross-app discovery. |
| `channel` | no | text | Logical channel name (1..64 UTF-8 chars). Omitted defaults to `"default"`. Distinct channels allow one napplet to open separate reliable and lossy sessions for the same room. |
| `scope` | no | `Scope` | Omitted defaults to `"all"` (runtime bridges local/mesh and internet according to policy). |
| `access` | no | `AccessPolicy` | Omitted defaults to `{ "kind": "unlisted" }`. |
| `identity` | no | `IdentityMode` | Omitted defaults to `"ephemeral"`. |
| `privacy` | no | `PrivacyPosture` | Omitted defaults to `"direct"`. |
| `admission` | no | `AdmissionMode` | Omitted defaults to `"auto"`, or `"host"` when `access.kind` is `"network"` or `"invite"`. |
| `delivery` | no | `DeliveryOptions` | Requested whole-session delivery semantics. |
| `signaling` | no | `SignalingHints` | Optional signaling relay hints. |
| `title` | no | text | Optional human-readable session title (1..80 UTF-8 chars, plain text) for listings. |
| `summary` | no | text | Optional short description (0..160 UTF-8 chars, plain text) for listings. |
| `capacity` | no | integer | Optional maximum participant count (`2..64`), including host. |

`ListingPatch` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `title` | no | text | Updated listing title (1..80 UTF-8 chars, plain text). |
| `summary` | no | text | Updated plain-text summary (0..160 UTF-8 chars). |
| `status` | no | `ListingStatus` | `"open"`, `"full"`, or `"closed"`. Setting `"closed"` withdraws discovery visibility without closing active peer connections. |
| `capacity` | no | integer | Updated maximum participant count (`2..64`). |

`ListQuery` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `protocol` | yes | text | Exact protocol label to match. |
| `protocolAddress` | no | text | Optional protocol coordinate filter. |
| `scope` | no | `Scope` | Omitted defaults to `"all"`. |
| `limit` | no | integer | `1..50`; omitted defaults to `20`. |

`Listing` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Opaque runtime-minted listing identifier scoped to this napplet endpoint. |
| `protocol` | yes | text | Advertised protocol label. |
| `protocolAddress` | no | text | Advertised protocol coordinate, if present. |
| `scope` | yes | `"internet"` or `"local"` | Where this listing was discovered. |
| `access` | yes | `AccessKind` | Gate advertised by the host. |
| `identityRequired` | yes | `IdentityMode` | `"account"` if the host requires a verified Nostr account, else `"ephemeral"`. |
| `title` | no | text | Untrusted plain text from the host. |
| `summary` | no | text | Untrusted plain text from the host. |
| `hostPubkey` | no | text | 64-hex Nostr pubkey of the listing author, when authenticated. |
| `capacity` | no | integer | Advertised maximum participants. |
| `participants` | no | integer | Advertised current participant count. |
| `status` | yes | `ListingStatus` | Current advertised status. |
| `expiresAt` | no | integer | Unix timestamp in seconds when the listing expires unless refreshed. |

`ListingPage` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `listings` | yes | list of `Listing` | Discovered live sessions the user is eligible to see. |
| `complete` | yes | boolean | `false` if one or more queried discovery sources failed or timed out. |

`JoinRequest` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `listingId` | no | text | Join a listing returned by `list` or discovered via shell launch. Mutually exclusive with `inviteId` and raw `room`. |
| `inviteId` | no | text | Join an inbound invitation delivered via an `invite` event. Mutually exclusive with `listingId` and raw `room`. |
| `protocol` | no | text | Required when joining by raw `room`; ignored if `listingId` or `inviteId` supplies it. |
| `room` | no | text | Join an unlisted or shared-code room directly (1..`maxRoomLength` UTF-8 chars). |
| `channel` | no | text | Logical channel name (1..64 UTF-8 chars); omitted defaults to `"default"`. |
| `passphrase` | no | text | Required when joining a `"passphrase"`-gated listing or passphrase-derived room (1..256 UTF-8 chars). Never leaves the runtime. |
| `identity` | no | `IdentityMode` | Omitted defaults to `"ephemeral"`, or `"account"` when required by a selected listing or invite. |
| `privacy` | no | `PrivacyPosture` | Omitted defaults to `"direct"`. |
| `delivery` | no | `DeliveryOptions` | Requested whole-session delivery semantics. |
| `signaling` | no | `SignalingHints` | Optional signaling relay hints. |

`SessionInfo` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Runtime-assigned session identifier scoped to this napplet endpoint. |
| `role` | yes | `"host"` or `"guest"` | Whether this endpoint created (`"host"`) or joined (`"guest"`) the session. |
| `protocol` | yes | text | Session protocol label. |
| `channel` | yes | text | Active channel name. |
| `state` | yes | `SessionState` | Current session lifecycle state. |
| `room` | no | text | Shareable room identifier for `"unlisted"` or `"open"` sessions (omitted when passphrase-derived and withheld by policy). |
| `identity` | yes | `IdentityMode` | Actual identity mode established by the shell. |
| `selfPeerId` | yes | text | Runtime-assigned identifier representing this local endpoint within the session. |
| `privacy` | yes | `PrivacyPosture` | Actual network privacy posture enforced by the shell. |
| `admission` | yes | `AdmissionMode` | Active admission mode (`"host"` or `"auto"`). |
| `delivery` | yes | `DeliveryOptions` | Actual whole-session delivery semantics established (never silently changed after open). |
| `maxPayloadBytes` | yes | integer | Effective payload byte limit for this session. |
| `signaling` | yes | `ActiveSignaling` | Signaling relays actually used by the runtime. |
| `listingId` | no | text | Present if the host session is actively listed. |

`HostResult`, `JoinResult`, and `SessionResult` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `session` | yes | `SessionInfo` | Current session snapshot. |

`InviteRequest` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `pubkeys` | no | list of text | Optional list of 64-hex recipient Nostr pubkeys (`1..16`). When omitted, the shell MAY present a user recipient picker. |
| `includePassphrase` | no | boolean | For `"passphrase"` rooms, whether the shell may include the room secret inside the encrypted invite. Omitted means `false`. |
| `expiresInSeconds` | no | integer | Optional invite lifetime (`60..86400`). |

`InviteResult` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `status` | yes | `"sent"` or `"cancelled"` | `"sent"` means the runtime accepted delivery responsibility, not that any recipient joined. |
| `count` | no | integer | Number of recipients queued for delivery when `status` is `"sent"`. |

`AdmitResult` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `status` | yes | `"accepted"`, `"rejected"`, or `"expired"` | Terminal admission decision for `requestId`. |

`PeerInfo` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Runtime-assigned opaque peer identifier unique within the session. |
| `identity` | yes | `IdentityMode` | Shell-attested peer identity mode (`"account"` or `"ephemeral"`). |
| `pubkey` | no | text | 64-hex authenticated signaling pubkey. Represents the peer's Nostr account ONLY when `identity` is `"account"`. |
| `transport` | no | `TransportClass` | Coarse path class (`"local"`, `"mesh"`, `"direct"`, `"relayed"`). Never exposes raw IP addresses, SDP, or ICE candidates. |

`RendezvousEvent` variants:

| Variant | Required fields | Optional fields |
|---------|-----------------|-----------------|
| state | `type: "state"`, `sessionId` (`text`), `state` (`SessionState`) | none |
| request | `type: "request"`, `sessionId` (`text`), `requestId` (`text`), `peer` (`PeerInfo`) | `expiresAt` (`integer`) |
| peer | `type: "peer"`, `sessionId` (`text`), `peer` (`PeerInfo`), `state` (`PeerState`) | `reason` (`FailureReason`) |
| message | `type: "message"`, `sessionId` (`text`), `from` (`text`), `payload` (`any`) | none |
| bytes | `type: "bytes"`, `sessionId` (`text`), `from` (`text`), `bytes` (`RendezvousBytes`) | none |
| stats | `type: "stats"`, `sessionId` (`text`), `peerId` (`text`) | `rttMs` (`number`), `transport` (`TransportClass`) |
| invite | `type: "invite"`, `inviteId` (`text`), `protocol` (`text`), `hostPubkey` (`text`) | `title` (`text`), `expiresAt` (`integer`) |
| closed | `type: "closed"`, `sessionId` (`text`) | `reason` (`FailureReason`) |

### Semantics

#### Input Validation and Forward Compatibility

- Runtimes MUST validate all recognized fields and ranges before opening sockets, publishing adverts, or prompting the user, and return `"invalid request"` on malformed input.
- Omitted optional fields take their documented defaults. Explicit `null` values on optional request fields MUST be rejected with `"invalid request"`.
- Runtimes MUST ignore unknown top-level optional fields on `HostRequest` and `JoinRequest` so incremental extensions can be tested without breaking strict shells.
- A request specifying an unknown or foreign `sessionId`, `listingId`, `inviteId`, or `requestId` MUST fail with `"invalid request"` without revealing whether the identifier exists for another endpoint.
- Only the `"host"` role may call `update`, `invite`, or `admit`; a `"guest"` calling these operations MUST fail with `"policy denied"`.

#### Privacy Posture and Identity Enforcement (No Silent Downgrade)

- If a caller requests `privacy: "relayed"` and the runtime cannot guarantee that host and server-reflexive IP addresses are withheld (for example, it has neither a TURN relay nor an IP-private mesh), the runtime MUST fail `host` or `join` with `"privacy unsupported"`. It MUST NOT silently downgrade to `"direct"`.
- If a caller requests `identity: "account"` and no user account is signed in, the runtime MUST fail with `"identity unavailable"`.

#### Pre-Connection Admission (`admission: "host"`)

When `admission` is `"host"`:

- Upon receiving a remote peer's presence `hello`, the runtime MUST emit a `request` event to the hosting napplet and MUST NOT send an SDP offer, SDP answer, ICE candidates, or direct network addresses to that peer until the napplet calls `admit(sessionId, requestId, true)`.
- If the napplet calls `admit(sessionId, requestId, false)` or does not respond before `expiresAt` (runtime-chosen bounded timeout, SHOULD be 15..30 seconds), the runtime MUST drop the peer silently with zero network metadata revealed.
- For `"network"` and `"invite"` gates, the runtime MUST verify gate eligibility (follow graph, NIP-51 list membership, or the host's private invite set) before emitting `request` or admitting the peer.
- If `admit` is called after `expiresAt` before any decision settled, the runtime returns `{ "status": "expired" }`. Calling `admit` again for an already-settled `requestId` MUST fail with `"invalid request"` without changing peer state.

#### Delivery, Binary Payloads, Ordering, and Retries

- `delivery.ordered` defaults to `true`; omitted `delivery.maxRetransmits` means reliable delivery. Delivery semantics are fixed for the entire session and MUST be negotiated during signaling; peers whose shells established different delivery semantics MUST NOT be joined.
- `send` and `sendBytes` return success once locally queued (local acceptance, not remote delivery). When `to` is omitted, payloads broadcast to all currently joined peers; when `to` is present, delivery targets only that joined `peer.id`. If no eligible joined peer exists, return `"no peers"`. If local send queues are saturated, return `"queue full"` without partially queuing a broadcast.
- Correlation `id`s do not provide automatic deduplication or exactly-once execution. Retrying `send`, `sendBytes`, `host`, `join`, or `invite` after a timeout MAY duplicate application messages or invitations; napplets requiring deduplication MUST carry application-level sequence numbers or identifiers.
- Calling `close` on an already-closed `sessionId` owned by the same endpoint is idempotent and MUST NOT emit a duplicate `closed` event.
- Per-session `rendezvous.event` deliveries MUST preserve causal ordering: a `peer` event with `state: "joined"` precedes `message` or `bytes` events from that peer, and `closed` is terminal. After `close()` or a terminal `closed` event, the runtime MUST suppress all late events for that `sessionId`.

## Interoperability Wire Profile (`rendezvous/1`)

A runtime implementing NAP-RENDEZVOUS for internet sessions MUST implement this baseline wire profile so two independent shells interoperate without shell-specific adapters. Runtimes MAY additionally bridge local LAN, proximity, or FIPS mesh transports transparently behind the same API.

### 1. Signaling Wire (Nostr Kind `25050`)

- **Event kind:** `25050` (ephemeral Nostr event).
- **Room tag (shell-neutral):** `["r", <hex>]`, where `<hex>` is lowercase hex SHA-256 of canonical UTF-8 JSON `["rendezvous/1", room, channel, protocol]` (no whitespace outside strings). No shell-specific host identity, URL, or build hash enters the tag, so different shells and napplet revisions compute the same filter.
- **Expiration:** Every signaling event MUST carry `["expiration", "<unix-seconds>"]` (NIP-40) set to `now + 60` seconds.
- **Presence (`hello` / `bye`):** Unencrypted JSON payload `{ "v": "rendezvous/1", "type": "hello" | "bye", "nonce": "<unique session incarnation id>", "identity": "account" | "ephemeral", "delivery": { "ordered": boolean, "maxRetransmits": integer | null, "bytes": boolean, "maxPayloadBytes": integer } }`.
  - A new `nonce` from a known signaling pubkey MUST immediately retire the previous peer incarnation and reject stale offers or answers addressed to the retired nonce (prevents rejoin stalls after reload or mobile sleep).
- **Negotiation (`offer` / `answer`):** NIP-44 encrypted to the recipient pubkey with `["p", <recipient pubkey>]`. Decrypted JSON includes `v`, `type`, `nonce` (sender's), `to` (recipient's `nonce`), `delivery`, and `sdp` (complete non-trickle SDP after ICE gathering).
  - The lexicographically lower signaling pubkey initiates the offer, except when `admission: "host"` defers negotiation until admission succeeds.
- **Retries and relay resilience:**
  - Runtimes MUST re-announce `hello` and retry unanswered `offer`s periodically (SHOULD be ~2 seconds) until peers connect or the session closes.
  - Runtimes MUST treat a signal publish as succeeded as soon as any connected signaling relay accepts it (first-ack), and SHOULD omit relays known to refuse ephemeral kind `25050` whenever another signaling relay is available.
  - Runtimes MUST report the actually-used signaling relays in `SessionInfo.signaling.relays`.
- **Transitional compatibility:** Runtimes migrating from `soy-rtc/1` MAY dual-speak `soy-rtc/1` alongside `rendezvous/1` and answer each peer in the profile it spoke.

### 2. Internet Session Adverts and Invites (Kinds `35050` and `2050`)

- For `"open"`, `"passphrase"`, `"network"`, and `"invite"` sessions with internet scope, runtimes SHOULD publish and query addressable kind `35050` adverts and send/receive NIP-59 gift-wrapped kind `2050` invites following the session advert and invite model in [Discussion #149](https://github.com/napplet/naps/discussions/149), without requiring napplets to sign raw Nostr events directly.
- The runtime owns NIP-40 expiration refresh while the host session is alive and MUST publish a `"closed"` withdrawal update when `close` is called or the napplet endpoint terminates.
- For `"passphrase"` sessions, the advert carries ONLY KDF salt and parameters -- NEVER the passphrase or derived room identifier.

### 3. NAT Traversal and ICE Policy

- Internet-capable runtimes using WebRTC SHOULD configure at least one host-trusted STUN server so peers behind ordinary NATs gather public reflexive candidates, and MAY configure host-trusted TURN relays or FIPS mesh traversal.
- **No shared TURN server is required across shells:** Each runtime authenticates only with its own configured `iceServers`. When either peer allocates a `relay` candidate on its own TURN server and includes it in SDP, the remote shell connects directly to that public relay address without credentials or foreign `iceServers` configuration.
- Runtimes MUST NOT insert untrusted `stun:` or `turn:` URLs supplied by a napplet or remote session advert into `RTCPeerConnection.iceServers` (prevents pre-admission IP disclosure and private-network probing).
- When `privacy: "relayed"` is active, WebRTC runtimes MUST enforce relay-only transport (`iceTransportPolicy: "relay"`) or route exclusively over an IP-private mesh.

## Wire Protocol

`rendezvous.*` messages use the [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) wire format (`{ "type": "rendezvous.<action>", ...payload }`).

| Type | Direction | Payload fields |
|------|-----------|----------------|
| `rendezvous.info` | napplet -> shell | `id` |
| `rendezvous.info.result` | shell -> napplet | `id`, `features`, `maxPayloadBytes`, `maxRoomLength`, `transports` \| `id`, `error`, `reason` |
| `rendezvous.host` | napplet -> shell | `id`, `request` |
| `rendezvous.host.result` | shell -> napplet | `id`, `session` \| `id`, `error`, `reason` |
| `rendezvous.update` | napplet -> shell | `id`, `sessionId`, `patch` |
| `rendezvous.update.result` | shell -> napplet | `id`, `session` \| `id`, `error`, `reason` |
| `rendezvous.list` | napplet -> shell | `id`, `query` |
| `rendezvous.list.result` | shell -> napplet | `id`, `listings`, `complete` \| `id`, `error`, `reason` |
| `rendezvous.join` | napplet -> shell | `id`, `request` |
| `rendezvous.join.result` | shell -> napplet | `id`, `session` \| `id`, `error`, `reason` |
| `rendezvous.invite` | napplet -> shell | `id`, `sessionId`, optional `request` |
| `rendezvous.invite.result` | shell -> napplet | `id`, `status`, optional `count` \| `id`, `error`, `reason` |
| `rendezvous.admit` | napplet -> shell | `id`, `sessionId`, `requestId`, `accept` |
| `rendezvous.admit.result` | shell -> napplet | `id`, `status` \| `id`, `error`, `reason` |
| `rendezvous.send` | napplet -> shell | `id`, `sessionId`, `payload`, optional `to` |
| `rendezvous.send.result` | shell -> napplet | `id` \| `id`, `error`, `reason` |
| `rendezvous.sendBytes` | napplet -> shell | `id`, `sessionId`, `bytes`, optional `to` |
| `rendezvous.sendBytes.result` | shell -> napplet | `id` \| `id`, `error`, `reason` |
| `rendezvous.close` | napplet -> shell | `id`, `sessionId`, optional `reason` |
| `rendezvous.close.result` | shell -> napplet | `id` \| `id`, `error`, `reason` |
| `rendezvous.event` | shell -> napplet | `event` (`RendezvousEvent`) |

### Examples

**1. Minimum valid host (unlisted, ephemeral, direct):**

```json
-> { "type": "rendezvous.host", "id": "r1", "request": { "protocol": "whiteboard/1" } }
<- {
  "type": "rendezvous.host.result",
  "id": "r1",
  "session": {
    "id": "sess_01",
    "role": "host",
    "protocol": "whiteboard/1",
    "channel": "default",
    "state": "connecting",
    "room": "5052a15ff704c072a755ee855bc7977b7045c9dcf577cd9f0adb3965db19e3e1",
    "identity": "ephemeral",
    "selfPeerId": "p_self",
    "privacy": "direct",
    "admission": "auto",
    "delivery": { "ordered": true },
    "maxPayloadBytes": 16384,
    "signaling": { "relays": ["wss://relay.napplet.soy/", "wss://nos.lol/"] }
  }
}
```

**2. Invalid request rejected before side effects:**

```json
-> { "type": "rendezvous.host", "id": "r2", "request": { "protocol": "", "capacity": 999 } }
<- {
  "type": "rendezvous.host.result",
  "id": "r2",
  "error": "protocol must be 1..128 characters and capacity must be 2..64.",
  "reason": "invalid request"
}
```

**3. Privacy posture failure (no silent downgrade):**

```json
-> { "type": "rendezvous.join", "id": "r3", "request": { "protocol": "jam/1", "room": "5052a15ff704c072a755ee855bc7977b7045c9dcf577cd9f0adb3965db19e3e1", "privacy": "relayed" } }
<- {
  "type": "rendezvous.join.result",
  "id": "r3",
  "error": "This shell has no IP-private relay or mesh configured.",
  "reason": "privacy unsupported"
}
```

**4. Pre-connection admission (host rejects before IP exchange):**

```json
<- {
  "type": "rendezvous.event",
  "event": {
    "type": "request",
    "sessionId": "sess_01",
    "requestId": "req_9",
    "peer": { "id": "p_2", "identity": "account", "pubkey": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" },
    "expiresAt": 1796295030
  }
}
-> { "type": "rendezvous.admit", "id": "r4", "sessionId": "sess_01", "requestId": "req_9", "accept": false }
<- { "type": "rendezvous.admit.result", "id": "r4", "status": "rejected" }
```

**5. Endpoint isolation with overlapping correlation and session identifiers:**

Endpoint A and Endpoint B both send `{ "type": "rendezvous.host", "id": "r1", "request": { "protocol": "notes/1" } }`. Each receives only its own `rendezvous.host.result` for `"r1"`. If Endpoint B calls `rendezvous.send` using Endpoint A's `sessionId`:

```json
-> { "type": "rendezvous.send", "id": "r5", "sessionId": "sess_01", "payload": { "hello": true } }
<- { "type": "rendezvous.send.result", "id": "r5", "error": "Unknown session.", "reason": "invalid request" }
```

**6. Close and suppression of late events:**

```json
-> { "type": "rendezvous.close", "id": "r6", "sessionId": "sess_01", "reason": "done" }
<- { "type": "rendezvous.close.result", "id": "r6" }
<- { "type": "rendezvous.event", "event": { "type": "closed", "sessionId": "sess_01" } }
```

Any in-flight remote `message`, `bytes`, `peer`, `request`, or `stats` received after `close` is dropped and not delivered to the napplet.

**7. Settled admission retry rejected without mutating peer state:**

```json
-> { "type": "rendezvous.admit", "id": "r7", "sessionId": "sess_01", "requestId": "req_9", "accept": true }
<- { "type": "rendezvous.admit.result", "id": "r7", "error": "Admission request already settled.", "reason": "invalid request" }
```

### Error Handling

- Every request message carrying an `id` from an authenticated napplet endpoint receives exactly one `*.result` message carrying the same `id`.
- Success and error responses are mutually exclusive: an error result carries `id`, `error` (human-readable `text`), and `reason` (`FailureReason`), and MUST NOT include success fields (`session`, `listings`, `status`, `features`, etc.).
- Unauthenticated or unrouteable messages receive no response.

## Shell Behavior

- The shell MUST validate all inputs before opening sockets, publishing adverts, or prompting the user.
- The shell MUST obtain user consent before exposing network addresses, advertising a live session, or signing with the user's Nostr account (`identity: "account"`). Consent SHOULD be unified at the session level rather than prompting per refresh heartbeat.
- The shell MUST scope every `sessionId`, `listingId`, `inviteId`, `requestId`, and `peer.id` to the authenticated napplet endpoint (bound to verified manifest, artifact, and live instance); one napplet MUST NOT read, update, admit, send on, or close another endpoint's session even if identifiers collide.
- The shell MUST close all active sessions, tear down peer connections, withdraw published adverts, and suppress late events immediately when the napplet endpoint disconnects, reloads, or has permissions revoked.
- The shell MUST bound concurrent sessions, peers per session, signaling rate, and send/receive message rates according to runtime policy, returning `"queue full"` or `"policy denied"` on overload.
- The shell MAY surface active listings in native shell UI (such as a live rooms or nearby launcher) and launch the target napplet with a selected session when the user initiates a join.

## Security Considerations

- **No raw network or key access for napplets:** Napplets never hold Nostr private keys, signaling keys, TURN credentials, `RTCPeerConnection` objects, or raw IP addresses.
- **No silent privacy downgrade:** A runtime MUST fail closed (`"privacy unsupported"`) rather than falling back from `"relayed"` to `"direct"` when IP-private transport is unavailable.
- **Pre-connection IP protection:** Under `admission: "host"`, rejected or timed-out peers receive zero SDP or ICE candidates, preventing IP harvesting by uninvited peers.
- **Passphrase isolation:** Passphrases are used strictly inside the runtime KDF to derive the room identifier; they MUST NOT appear in adverts, logs, signaling events, or error strings.
- **Untrusted peer payloads and listing text:** All `message`, `bytes`, `title`, and `summary` values are untrusted remote input; shells MUST render listing text as plain text and napplets MUST validate all application payloads and authority rules.
- **ICE and relay SSRF prevention:** Untrusted `signaling.relays` hints MUST be restricted to public `wss://` unicast hosts (and ignored in isolated loopback-only previews); untrusted `stun:` or `turn:` URLs from napplets or adverts MUST NEVER be placed into `iceServers`.
- **Verified account attestation:** A runtime MUST NOT label a peer `identity: "account"` solely because it claimed so in JSON without verifying the signaling signature against an account-identity policy, and MUST distinguish account identity from ephemeral transport keys.

## Open Questions

Unresolved interoperability decisions to settle during review before finalizing:

1. **Relationship to [NAP-WEBRTC](https://github.com/napplet/naps/pull/59):** Should `NAP-RENDEZVOUS` replace `NAP-WEBRTC` as the single live-session NAP, or coexist with `NAP-WEBRTC` as a higher-level sibling sharing an internal transport stack?
2. **Protocol identity binding:** Should `protocol` remain a freeform versioned label (e.g. `"whiteboard/1"`) with optional `protocolAddress`, or require an addressable Nostr coordinate for public discovery?
3. **Passphrase KDF parameters:** Minimum and maximum iteration bounds for `pbkdf2-sha256` (balancing mobile latency against offline guessing).
4. **Account-identity attestation strength:** Whether `identity: "account"` requires signaling events signed directly by the user's Nostr key, or also accepts an account-signed session-key delegation proof to avoid repeated NIP-07 or bunker prompts during retries.

## Implementations

None yet -- draft specification for discussion in [Discussion #149](https://github.com/napplet/naps/discussions/149).

## Changelog

- `c82c0a6` - Propose cross-shell live sessions, discovery, pre-connection admission, privacy posture, and mandatory `rendezvous/1` wire profile.
