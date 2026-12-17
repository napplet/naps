NAP-INC
========

Inter-Napplet Communication
---------------------------

`draft`

**NAP ID:** NAP-INC
**Domain:** `inc`
**Depends:** none.
**Web binding ([NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)):** `window.napplet.inc`; domain presence signals availability.

## Description

NAP-INC lets napplets message each other through the runtime. Topics are loose publish/subscribe: the emitter does not know who, if anyone, receives. Channels are point-to-point connections to one peer endpoint, authorized once on open. The runtime routes every message and attests its sender. Topics carry napplet-to-napplet messages only. A channel peer is a napplet endpoint or, where the runtime offers one, a [shell endpoint](#shell-endpoints). The runtime offers its own capabilities through their own domains, never through INC.

## API Surface

| Operation | Parameters | Result | Wire |
|-----------|------------|--------|------|
| `emit` | `topic` or convention URI (`text`), optional `payload` (`any`) | none | `inc.emit` |
| `on` | `topic` (`text`), event handler for `IncEvent` | `Subscription` handle | `inc.subscribe` / `inc.subscribe.result` |
| `channel.open` | `target` (`text`, peer endpoint identifier) | `ChannelHandle` | `inc.channel.open` / `inc.channel.open.result` |
| `channel.onOpened` | handler for inbound `ChannelHandle` | `Subscription` handle | `inc.channel.opened` |
| `channel.list` | none | list of `ChannelInfo` | `inc.channel.list` / `inc.channel.list.result` |
| `channel.broadcast` | `payload` (`any`) | none | `inc.channel.broadcast` |
| `ChannelHandle.emit` | `payload` (`any`) | none | `inc.channel.emit` |
| `ChannelHandle.on` | event handler for `ChannelEvent` | `Subscription` handle | `inc.channel.event` |
| `ChannelHandle.onClosed` | handler for `ChannelClosed` | `Subscription` handle | `inc.channel.closed` |
| `ChannelHandle.close` | none | none | `inc.channel.close` |

### Schemas

`IncEvent` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `topic` | yes | text | Opaque topic name. Matched by exact string equality. |
| `sender` | yes | text | Runtime-attested emitting napplet endpoint identifier. |
| `payload` | no | any | Per-message data. See [Payloads](#payloads). |

`ChannelHandle` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Shell-assigned channel id. |
| `peer` | yes | text | Peer endpoint identifier. |

`ChannelEvent` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `channelId` | yes | text | Shell-assigned channel id. |
| `sender` | yes | text | Sender endpoint identifier. |
| `payload` | no | any | Channel payload. See [Payloads](#payloads). |

`ChannelClosed` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `channelId` | yes | text | Shell-assigned channel id. |
| `reason` | no | text | Runtime-supplied terminal reason. |

`ChannelInfo` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Shell-assigned channel id. |
| `peer` | yes | text | Peer endpoint identifier. |

`target`, `sender`, and `peer` are runtime-assigned endpoint identifiers. They
are opaque text, unique to a live endpoint within the runtime, and MUST NOT be
interpreted as a manifest `d` tag. The runtime MUST distinguish different
publishers, manifests, and simultaneous instances. It MUST bind each identifier
to the authenticated endpoint and its verified manifest and artifact, including
root and snapshot manifests without a `d` tag. An identifier MUST NOT be reused
for another endpoint during the runtime session. A channel remains bound to the
endpoint authorized at open; a restart or replacement requires a new channel.

Callers obtain peer identifiers from runtime-attested INC events or an explicit
runtime-authorized peer selection. These identifiers do not imply catalog
membership or installation permission, and are not interchangeable with catalog
identifiers exposed by other domains. Identifier encoding is runtime policy.
`id` and `channelId` are separate shell-assigned opaque channel identifiers.

**`emit(topic, payload?)`** — Broadcasts a message to all napplets subscribed to
the given topic. A napplet MAY supply a convention URI as `topic`; the runtime
transposes its query parameters into `payload` before routing. Fire-and-forget —
there is no delivery confirmation. The runtime derives `sender` from the
authenticated emitting endpoint and includes its endpoint identifier in delivered events. The
emitter cannot set or override `sender`.

**`on(topic, callback)`** — Subscribes to messages on a topic. The callback receives an `IncEvent` with the topic, sender endpoint identifier, and payload. Returns a `Subscription` handle with a `close()` method to unsubscribe. Multiple subscriptions to the same topic are independent.

### Convention URI transposition

The developer-facing convention URI is
`napplet:<archetype>/<intent>[...?params]`. Its path is the stable topic. Its
query is shallow payload sugar.

When `emit` receives a convention URI with a query, the runtime MUST:

1. Remove the query from the routed topic.
2. Percent-decode each unique `name=value` pair as text.
3. Place those pairs in a map of text to text and use that map as `payload`.

The runtime MUST NOT coerce query values to boolean, number, or null. A `+` is a
literal plus sign, not a space. A convention URI with a fragment, malformed
percent-encoding, a repeated name, or an explicit `payload` argument alongside
query parameters MUST be rejected before emission. Structured or non-text data
MUST use the explicit `payload` argument with a queryless topic.

This transposition is part of the `emit` operation. Topic routing still uses
exact equality over the resulting stable topic.

**`channel.open(target)`** — Opens a point-to-point channel to a napplet
identified by its endpoint identifier. The shell validates the target and checks ACL on open.
The opener receives a `ChannelHandle`. The runtime enqueues the target's
notification before it sends the opener's result (see
[Channel management](#channel-management)). If the target is not found,
has no live endpoint, cannot receive the notification, or is ACL-denied, the
request fails. The shell validates once on open. Subsequent messages flow
without per-message authorization.

**`channel.onOpened(callback)`** — Receives a `ChannelHandle` when a peer opens
a channel to this napplet. The handle identifies the same channel as the
opener's handle and supports the same `emit`, `on`, `onClosed`, and `close`
operations. Its `peer` is the runtime-attested opener endpoint identifier. This notification is
not an authorization prompt. The runtime has already applied channel ACL.

**`channel.list()`** — Returns informational snapshots of this napplet's active
inbound and outbound channels. `ChannelInfo` is not a handle and does not attach
the caller to a channel.

**`channel.broadcast(payload)`** — Sends a message to all open channel peers at once. Fire-and-forget.

**`ChannelHandle.emit(payload)`** — Sends a message to the channel peer. Fire-and-forget.

**`ChannelHandle.on(callback)`** — Receives messages from the channel peer. The callback receives a `ChannelEvent` with `channelId`, sender endpoint identifier, and `payload`.

**`ChannelHandle.onClosed(callback)`** — Receives the terminal `ChannelClosed`
record when either endpoint closes the channel or the runtime tears it down. A
handler registered after closure MUST be invoked with the retained terminal
record.

**`ChannelHandle.close()`** — Tears down the channel. Either endpoint may close.
Both handles become terminal and their `onClosed` handlers are notified via
`inc.channel.closed`.

### Payloads

The projection's value model defines the accepted payloads. A projection MAY
exclude values its carrier cannot deliver to every recipient, such as a value
that can be transferred only once. It MUST define how the runtime-provided
binding rejects an excluded payload before emission, so no recipient receives
it. The runtime MUST deliver each payload so the receiver gets a value equal to
the value sent, under the projection's value model. This guarantee is only as
strong as that model. The runtime MUST NOT route or authorize on
payload content. It MAY measure payload size to enforce limits. The
runtime-provided binding MUST reject a topic `emit` that exceeds a size limit
before emission. The shell MUST NOT route an oversized `inc.emit`; topics carry
no delivery confirmation. Channel limits follow
[Channel management](#channel-management). Receivers validate payload content.

## Wire Protocol

INC operations use the [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) wire format (`{ "type": "domain.action", ...payload }`).

### Topics

| Type | Direction | Payload fields |
|------|-----------|----------------|
| `inc.emit` | napplet -> shell | `topic`, `payload`? |
| `inc.subscribe` | napplet -> shell | `id`, `topic` |
| `inc.subscribe.result` | shell -> napplet | `id` |
| `inc.unsubscribe` | napplet -> shell | `topic` |
| `inc.event` | shell -> napplet | `topic`, `sender` (endpoint identifier), `payload`? |

Messages without `id` are fire-and-forget. `inc.emit` carries the stable topic
and transposed payload, never the developer-facing convention URI.

### Channels

| Type | Direction | Payload fields |
|------|-----------|----------------|
| `inc.channel.open` | napplet -> shell | `id`, `target` (endpoint identifier string) |
| `inc.channel.open.result` | shell -> napplet | `id`, `channelId`?, `peer`? (endpoint identifier), `error`? |
| `inc.channel.opened` | shell -> target napplet | `channelId`, `peer` (endpoint identifier) |
| `inc.channel.emit` | napplet -> shell | `channelId`, `payload`? |
| `inc.channel.event` | shell -> napplet | `channelId`, `sender` (endpoint identifier), `payload`? |
| `inc.channel.broadcast` | napplet -> shell | `payload`? |
| `inc.channel.list` | napplet -> shell | `id` |
| `inc.channel.list.result` | shell -> napplet | `id`, `channels` (ChannelInfo array) |
| `inc.channel.close` | napplet -> shell | `channelId` |
| `inc.channel.closed` | shell -> napplet | `channelId`, `reason`? (string) |

`inc.channel.opened` and `inc.channel.closed` are runtime pushes routed by
`channelId`. Ordering rules are in [Channel management](#channel-management).

### Examples

**Emit a convention URI:**
```
emit("napplet:profile/open?pubkey=abc123...")
```

The runtime transposes the call before sending the wire message:

```
-> { "type": "inc.emit", "topic": "napplet:profile/open", "payload": { "pubkey": "abc123..." } }
```
No response — fire-and-forget.

**Subscribe:**
```
-> { "type": "inc.subscribe", "id": "a1", "topic": "napplet:profile/open" }
<- { "type": "inc.subscribe.result", "id": "a1" }
```

**Event delivery:**
```
<- { "type": "inc.event", "topic": "napplet:profile/open", "sender": "endpoint-social-feed", "payload": { "pubkey": "abc123..." } }
```

**Unsubscribe:**
```
-> { "type": "inc.unsubscribe", "topic": "napplet:profile/open" }
```

**Open channel:**

Assume the opener endpoint identifier is `endpoint-music-controller` and the target endpoint identifier is
`endpoint-media-player`:

```
opener -> { "type": "inc.channel.open", "id": "ch1", "target": "endpoint-media-player" }
target <- { "type": "inc.channel.opened", "channelId": "c-abc", "peer": "endpoint-music-controller" }
opener <- { "type": "inc.channel.open.result", "id": "ch1", "channelId": "c-abc", "peer": "endpoint-media-player" }
```

The opener and target bindings each materialize a `ChannelHandle` for `c-abc`.

**Channel emit:**
```
opener -> { "type": "inc.channel.emit", "channelId": "c-abc", "payload": { "command": "play", "track": 3 } }
target <- { "type": "inc.channel.event", "channelId": "c-abc", "sender": "endpoint-music-controller", "payload": { "command": "play", "track": 3 } }
```
No response — fire-and-forget.

**Target reply:**
```
target -> { "type": "inc.channel.emit", "channelId": "c-abc", "payload": { "status": "playing", "track": 3 } }
opener <- { "type": "inc.channel.event", "channelId": "c-abc", "sender": "endpoint-media-player", "payload": { "status": "playing", "track": 3 } }
```

**Channel broadcast:**
```
-> { "type": "inc.channel.broadcast", "payload": { "announcement": "shutting down" } }
```

**List channels:**
```
-> { "type": "inc.channel.list", "id": "l1" }
<- { "type": "inc.channel.list.result", "id": "l1", "channels": [{ "id": "c-abc", "peer": "endpoint-media-player" }, { "id": "c-def", "peer": "endpoint-chat-widget" }] }
```

**Close channel:**
```
-> { "type": "inc.channel.close", "channelId": "c-abc" }
<- { "type": "inc.channel.closed", "channelId": "c-abc" }
```

**Channel closed by peer or shell:**
```
<- { "type": "inc.channel.closed", "channelId": "c-abc", "reason": "peer destroyed" }
```

**Open error:**
```
<- { "type": "inc.channel.open.result", "id": "ch1", "error": "target not found" }
```

### Error Handling

`inc.subscribe.result` MAY include an `error` field (string) if the shell rejects the subscription. When `error` is present, the subscription was not registered.

```
<- { "type": "inc.subscribe.result", "id": "a1", "error": "topic rejected by ACL" }
```

`inc.channel.open.result` MAY include an `error` field if the channel cannot be opened. When `error` is present, no channel was created.

A successful `inc.channel.open.result` means the runtime created channel state
for both endpoints and enqueued the target's `inc.channel.opened` notification.
It does not mean the target registered an application handler or accepted the
channel's application semantics.

## Topic Conventions

Napplet conventions use the stable topic `napplet:<archetype>/<intent>` (e.g.,
`napplet:profile/open`). The payload carries per-message data. A producer MAY
emit the full convention URI; the runtime MUST transpose it before routing.
Consumers subscribe to the stable topic without query parameters.

The runtime treats every topic as opaque text. It MUST NOT parse, decode,
normalize, prefix-match, or wildcard-match a topic for routing, and MUST NOT
consume a topic itself instead of routing it to subscribers.

## Shell Behavior

### Topic routing

- The shell MUST route `inc.emit` messages to all napplets subscribed to the exact same complete topic string.
- The shell MUST copy the emitted `topic` unchanged into each delivered `inc.event`.
- The runtime MUST derive `sender` from the authenticated emitting endpoint and
  include its endpoint identifier in delivered `inc.event` messages. It MUST ignore or reject
  caller-supplied sender data.
- The shell MUST NOT deliver `inc.event` back to the emitting napplet (sender exclusion).
- The shell MUST respond to `inc.subscribe` with `inc.subscribe.result` carrying the same `id`.
- The shell MUST honor `inc.unsubscribe` by removing the subscription for that topic.
- The shell MAY enforce ACL checks on INC capabilities and reject subscriptions or emits that violate shell policy.

### Channel management

- The shell MUST respond to `inc.channel.open` with `inc.channel.open.result` carrying the same `id`.
- The shell MUST assign a `channelId` (opaque identifier) on successful channel open.
- The shell MUST validate that the target endpoint identifier exists and names a live napplet endpoint or shell endpoint before opening a channel.
- The runtime MUST derive the opener endpoint identifier from its authenticated endpoint. The
  opener cannot set or override `peer` in `inc.channel.opened`.
- The runtime MUST enqueue `inc.channel.opened` for the target before it sends a
  successful `inc.channel.open.result` to the opener. For each endpoint, handle
  creation MUST precede any `inc.channel.event` or `inc.channel.closed` for that
  channel.
- The runtime-provided binding MUST materialize a `ChannelHandle` from
  `inc.channel.opened` and retain it until at least one `channel.onOpened`
  handler receives it.
- The runtime-provided binding MUST retain incoming `inc.channel.event` messages
  until at least one `ChannelHandle.on` handler is registered for that channel.
  It MUST NOT silently discard buffered channel messages.
- The runtime-provided binding MUST retain the terminal `inc.channel.closed`
  record. A later `ChannelHandle.onClosed` registration MUST receive it.
- The shell MUST forward `inc.channel.emit` messages to the channel peer as `inc.channel.event`.
- After open, the runtime MUST NOT re-authorize individual channel messages.
  Authorization happens once, on open.
- The runtime MAY bound buffers, message rates, and payload sizes as policy.
  Limits apply per channel. When a limit prevents delivery on a channel, the
  runtime MUST close that channel and send `inc.channel.closed` with a `reason`
  to both endpoints. It MUST NOT silently drop a channel message or handle.
- The shell MUST send `inc.channel.closed` to both sides when a channel is torn down (graceful close, endpoint destruction, ACL revocation, or a limit above).
- The shell MUST respond to `inc.channel.list` with `inc.channel.list.result` listing the napplet's active channels.
- The shell MUST fan out `inc.channel.broadcast` to every open channel peer of
  the sender, excluding the sender itself. For each peer channel, the runtime
  MUST either deliver the payload or close that channel under the limit rule
  above. It MUST NOT silently skip a peer. Broadcast is not atomic: closing one
  channel does not close the others.
- The shell MUST clean up channel state when a napplet endpoint is destroyed, sending `inc.channel.closed` with `reason: "peer destroyed"` to the surviving endpoint.
- The shell MAY enforce ACL checks on `inc.channel.open` (e.g., restrict which endpoint identifiers a napplet can open channels to).
- The shell MAY impose a maximum number of concurrent channels per napplet.

### Shell endpoints

A shell endpoint is a channel peer that the shell owns instead of a napplet. An
example is a mixer or clock that napplets stream to. It exchanges application
data with napplets. It MUST NOT expose a capability that a NAP domain defines.

- A runtime MAY host shell endpoints. Hosting none is conformant.
- A shell endpoint's identifier is runtime-assigned from the same identifier
  space as napplet endpoints, unique within the runtime session, and never
  reused, including after the endpoint is disposed.
- A shell endpoint uses channels only. It MUST NOT emit, subscribe to, or
  receive topic messages.
- Either side MAY open a channel. A napplet opening a channel to a shell
  endpoint is subject to the same ACL as any other open. Napplets obtain a
  shell endpoint's identifier the same way as any peer identifier.
- Every channel rule above applies unchanged: ordering, limits, closure, list,
  and broadcast. Disposing a shell endpoint destroys it: its napplet peers
  receive `inc.channel.closed` with `reason: "peer destroyed"`.
- Napplets MUST handle a shell endpoint peer like any other peer.

### Direct carriers

When one end of a channel is a shell endpoint, the runtime MAY carry that
channel's `inc.channel.emit` traffic on a direct carrier instead of its routing
path. A direct carrier links the napplet's runtime-provided binding to the shell
endpoint for exactly one channel. The projection defines the carrier. Channels
between two napplet endpoints MUST NOT use a direct carrier: the runtime could
not close one without destroying an endpoint.

- **Establishment.** The runtime MUST establish the carrier only after the open
  is authorized, and MUST bind it to that one channel and its two endpoints.
- **Containment.** The carrier MUST stay inside the runtime-provided binding.
  Napplet code MUST NOT be able to reach, copy, or move it. A carrier that
  napplet code can hand to another context lets that context speak as the
  authorized endpoint.
- **Attestation.** Binding at open is the attestation. Every message the shell
  endpoint receives on the carrier comes from the napplet endpoint authorized at
  open. The binding sets `sender` in delivered `ChannelEvent`s to the
  runtime-assigned peer identifier, never to a value from the carrier.
- **Surface.** Operations, schemas, and wire messages are unchanged. Napplet code
  cannot observe whether a channel uses a direct carrier.
- **Ordering.** Messages on one carrier keep their emission order. The binding
  MUST NOT deliver a carrier message before it has materialized that channel's
  handle. It MUST buffer earlier arrivals under the retention rules above.
  `inc.channel.broadcast` still travels the runtime path, so its order relative
  to the carrier's messages is unspecified.
- **Limits.** The shell endpoint MUST enforce the channel's limits at its end of
  the carrier, under the limit rule above.
- **Closure.** The shell MUST be able to stop a direct carrier without
  cooperation from napplet code. Closing the shell's end MUST stop delivery in
  both directions. On any teardown of the channel, including graceful close,
  endpoint destruction, ACL revocation, and limits, the runtime MUST close the
  carrier and still deliver `inc.channel.closed` over its normal path.

## Security Considerations

Sender identity is runtime-enforced from the authenticated emitting endpoint.
There is no per-message signing. Runtime sender identification is the trust
boundary. A projection defines how its authenticated endpoint is bound.

### Topics

- Topic namespaces are not enforced — any napplet can emit on any topic. The shell MAY restrict topics via ACL.
- Payloads are opaque to the runtime (see [Payloads](#payloads)). Receivers validate content.
- Sender exclusion prevents echo loops but does not prevent a napplet from emitting messages on any topic. Receivers should check the `sender` endpoint identifier if sender identity matters for their use case.

### Channels

- Channel authorization is validated once on `inc.channel.open`. Sender attestation still applies to every channel message.
- An inbound `ChannelHandle` means runtime ACL permitted the channel. It does
  not imply application-level consent. The target MAY close it immediately.
- Unclaimed inbound handles and buffered messages consume runtime resources.
  The runtime SHOULD rate-limit opens and bound buffers per napplet, under the
  limit rule in [Channel management](#channel-management).
- Channel IDs are opaque. Napplets cannot enumerate or guess other channels' IDs. This prevents channel hijacking.
- A direct carrier moves routing out of the runtime, not authority. Its
  safety rests on containment: the binding holds the carrier where napplet code
  cannot reach it, as it holds the napplet's own carrier. A binding that leaks a
  carrier lets another context speak as the authorized endpoint on that channel.
- A shell endpoint is a peer, not a capability. Exposing a NAP-defined
  capability through a shell endpoint bypasses that domain's policy.
- `inc.channel.broadcast` reaches all open channel peers. Napplets SHOULD NOT send sensitive data via broadcast. For confidential communication, use a named channel with a specific target.

## Changelog

- `cdeaec3` - Introduced NAP-INC topic and channel communication.
- `6461e4b` - Adopted unnumbered convention topics for napplet messages.
- `f24a708` - Separated stable topic identity from per-message payload data.
- `8782bb1` - Added runtime transposition from convention URI parameters to topic payload data.
- `13fed4b` - Made sender attestation runtime-derived and carrier-neutral.
- `6446441` - Made channel handles symmetric with target attachment, delivery ordering, and terminal notification.
- `24ab958` - Replaced bare dTag peer identity with authenticated endpoint identifiers for all manifest kinds and adopted injected-domain availability.
- `739a5c8` - Removed virtual-relay remnants: no shell-intercepted topics or host transport detail; payloads are projection-defined and delivered unchanged; channel limits close with a reason instead of dropping.
- `fc05e0b` - Allowed runtimes to measure payload size for limits while forbidding alteration and content-based routing or authorization.
- `b4a31a1` - Stated channel-open ordering as target notification enqueued before the opener's result, not cross-endpoint receipt order.
- `8aafd61` - Let the projection exclude payloads its carrier cannot deliver to every recipient, rejected by the binding before emission.
- `9bb2c1c` - Made receiver-observed value equality under the projection's model the sole payload delivery rule.
- `7aff1ef` - Required the binding to reject oversized topic emits before emission; the shell does not route an oversized `inc.emit`.
- `b0cb301` - Applied channel limits per channel; broadcast delivers or closes each peer channel, never silently skips one, and is not atomic.
- `c49881f` - Added optional shell endpoints as channel-only peers, and direct carriers for channels with a shell endpoint: established after authorization, contained in the binding, closable by the shell, with the wire and API unchanged.
