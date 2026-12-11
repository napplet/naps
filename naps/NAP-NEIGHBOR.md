NAP-NEIGHBOR
============

Neighborhoods and Addresses
---------------------------

`draft`

**NAP ID:** NAP-NEIGHBOR
**Domain:** `neighbor`
**Depends:**
- `relay` — capability · optional — `neighborhood:` addresses are accepted as the `relay` of `relay.subscribe`.
- `outbox` — capability · optional — the same addresses are accepted in `OutboxPublishOptions.relays` and the read-option `relays` of `outbox.*`.
- `resource` — capability · optional — the same addresses are honored as a BUD-10 `xs` hint in `blossom:` URIs passed to `resource.bytes`.
- `upload` — capability · optional — the same addresses are accepted as an upload destination where the `upload` domain offers one.
**Web binding ([NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)):** `window.napplet.neighbor`; domain presence signals availability.

## Description

A **neighborhood** is a propagation channel with a meaning ("home", "sports
club", "festival"). The user's runtime has **peers**: people it set up a
direct connection with. Each connection carries some of the user's
neighborhoods. An event published into a neighborhood goes to the peers that
carry it, who may pass it on to their own peers in that neighborhood, and so
on, within limits each runtime sets.

Nobody controls who ends up in a neighborhood. The user decides only which of
their own connections carry it; the rest is social. A neighborhood may reach
any number of people, and no participant can list them.

NAP-NEIGHBOR tells a napplet which neighborhoods the user carries, which of
the user's peers carry each one, and how to reach them. It carries no data.
For each neighborhood and each peer it returns an **address** (a
`neighborhood:` URI). The napplet passes it to the domains it already uses
(`relay`, `outbox`, `resource`, `upload`).
The runtime recognizes the addresses it minted and carries the traffic however
it chooses. The contract names no transport.

A napplet may also ask the user to start, join, share or leave a
neighborhood. The shell mediates every such request.

A runtime MAY implement the **proximity extension** (see below): an
auto-accepted neighborhood named `nearby`, carried on connections to devices
physically close to the user. Not every runtime has
radios; the core NAP works without it.

## API Surface

| Operation | Parameters | Result | Wire |
|-----------|------------|--------|------|
| `info` | none | `NeighborInfo` | `neighbor.info` / `neighbor.info.result` |
| `list` | none | list of `Neighborhood` | `neighbor.list` / `neighbor.list.result` |
| `peers` | `neighborhood` (text) | list of `Peer` | `neighbor.peers` / `neighbor.peers.result` |
| `create` | `request` (`CreateRequest`) | `Neighborhood` | `neighbor.create` / `neighbor.create.result` |
| `invite` | `neighborhood` (text), optional `candidates` (list of text) | `InviteResult` | `neighbor.invite` / `neighbor.invite.result` |
| `leave` | `neighborhood` (text) | none | `neighbor.leave` / `neighbor.leave.result` |
| `setOffer` | `neighborhood` (text), `offer` (`Offer`) | `Offer` | `neighbor.setOffer` / `neighbor.setOffer.result` |
| `mute` | `neighborhood` (text), `author` (text), `muted` (boolean) | none | `neighbor.mute` / `neighbor.mute.result` |
| `onEvent` | handler for `NeighborEvent` | `Subscription` handle | `neighbor.event` |

### Schemas

Enums:

| Name | Values |
|------|--------|
| `Feature` | `create`, `invite`, `leave`, `offer`, `mute`, `nearby`, `napplet-updates` |
| `LinkClass` | `proximity` (proximity extension only), `local`, `internet` |

`NeighborInfo` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `features` | yes | list of `Feature` | Operations and extensions this runtime offers. |
| `services` | yes | list of text | Service names peers may offer (see `Offer.services`). |

`Neighborhood` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Opaque, minted per napplet. |
| `name` | yes | text | Display name. Not unique. |
| `autoAccept` | yes | boolean | New peers carrying it are accepted without asking. Anyone using the same name joins the same auto-accepted neighborhood. |
| `peers` | yes | integer | The user's peers that carry it. |
| `reachable` | yes | integer | Of those, reachable now. Reported, not promised. |
| `address` | no | text | `neighborhood:` URI for the whole neighborhood. |
| `offer` | no | `Offer` | What the user offers peers in it. Present only with the `offer` feature. |

`Peer` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `id` | yes | text | Opaque, minted per napplet and neighborhood. Not a social identity. |
| `name` | no | text | Display name: the user's own name for this peer, else the name the peer asked to be called. Not unique, not verified. |
| `reachable` | yes | boolean | |
| `link` | no | `LinkClass` | Coarse class of the current path. |
| `services` | yes | list of text | Services this peer offers in this neighborhood. |
| `address` | no | text | `neighborhood:` URI for this peer, scoped to this neighborhood. |

`Offer` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `relayRead` | yes | boolean | Peers may read this neighborhood's events from the user. |
| `relayWrite` | yes | boolean | Peers may send events to the user in this neighborhood. |
| `relayOwn` | yes | boolean | Peers may also read events the user keeps outside any neighborhood. |
| `blobRead` | yes | boolean | Peers may fetch blobs that arrived through, or were published into, this neighborhood. |
| `blobWrite` | yes | boolean | Peers may upload blobs to the user in this neighborhood. |
| `blobOwn` | yes | boolean | Peers may also fetch blobs the user keeps outside any neighborhood. |
| `services` | no | list of text | Further runtime-defined service names. |

`CreateRequest` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `name` | yes | text | |
| `autoAccept` | no | boolean | Omitted means `false`. |

`InviteResult` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `status` | yes | `"sent"` or `"cancelled"` | `sent` means the runtime took delivery responsibility, not that anyone accepted. |
| `count` | no | integer | Invitations sent. |

`NeighborEvent` variants:

| Variant | Required fields | Optional fields |
|---------|-----------------|-----------------|
| neighborhood | `type: "neighborhood"`, `change: "added" \| "removed" \| "changed"`, `neighborhood: text` | none |
| peer | `type: "peer"`, `neighborhood: text`, `peer: text`, `change: "added" \| "removed" \| "reachable" \| "unreachable" \| "changed"` | none |

**`info()`** reports features and service names. A napplet MUST check
`features` before calling an operation it names.

**`list()`** returns every neighborhood the user carries.

**`peers(neighborhood)`** returns the user's own peers that carry that
neighborhood. It never describes anyone further away; nobody knows who that
is.

**`create(request)`** asks the user to start a neighborhood. With
`autoAccept`, it joins the auto-accepted neighborhood of that name, which
others may already carry. Without it, the neighborhood is new, even if another
has the same name; it reaches people only as the user shares it. It resolves after the user
confirms.

**`invite(neighborhood, candidates?)`** asks the user to share a neighborhood
with people. `candidates` are `Peer.id` values from other neighborhoods this
napplet can see: the shell asks those peers to carry this neighborhood too.
The shell MAY also offer ways to set up new peers.

**`leave(neighborhood)`** asks the user to stop carrying a neighborhood on all
their connections.

**`setOffer(neighborhood, offer)`** asks the user to change what they offer
peers in that neighborhood. It resolves to the offer actually in force.

**`mute(neighborhood, author, muted)`** hides, and stops passing on, events by
`author` (a Nostr public key, hex) in that neighborhood. This is local; nobody
else is told.

**`onEvent(handler)`** receives neighborhood and peer changes.

### Addresses

An address is a URI with the scheme `neighborhood:`. It is minted by the
runtime, per napplet, and names a neighborhood, or one peer as seen in one
neighborhood. The same address serves relay and blob traffic.

- A napplet MUST NOT parse, construct or modify an address. Only the scheme is
  specified; everything after it is opaque.
- A napplet MUST NOT expect an address to work in another napplet or another
  runtime.
- The scheme is not tied to any network or name system. It never resolves
  through DNS.

| Use | How |
|-----|-----|
| Read a neighborhood | `relay.subscribe(filters, { relay: <address> })` |
| Publish into it | `outbox.publish(template, { relays: [<address>], toOutbox: false })` |
| Fetch a blob from it | `resource.bytes("blossom:<sha256>.<ext>?xs=<address>")` (`xs` percent-encoded) |
| Upload into it | `upload` with `<address>` as destination, where offered |

A peer address reaches that peer only. Its traffic is not passed on.

### Proximity extension

Optional. A runtime that can sense nearby devices (radio, local network, tap)
MAY implement it and lists `nearby` in `info.features`. A runtime without it
omits `nearby`, never returns the `nearby` neighborhood, and never reports
`link: "proximity"`. Napplets MUST work without it.

It adds:

- **The `nearby` neighborhood.** Auto-accepted, named `nearby`, maintained by
  the runtime, carried on short-lived connections to devices close to the user
  right now. `create`,
  `invite` and `setOffer` on it fail with `"unsupported"`. Peers come and go
  as they move in and out of range, and their ids MAY change between
  encounters.
- **`LinkClass` `proximity`.** A peer's current path is a direct, local radio
  or physical link.
- **In-person invitations.** For `invite`, the shell MAY offer tap, scan or
  nearby discovery as ways to reach people. Which ones is runtime choice and
  not visible to the napplet.

How the runtime discovers devices (Bluetooth LE, Wi-Fi Aware, NFC, a LAN, …) is
outside this NAP.

### Napplet-updates extension

Optional. A runtime that carries napplet updates through neighborhoods lists
`napplet-updates` in `info.features`. Napplets MUST work without it.

An update is a manifest event that replaces the installed napplet's manifest:
the same publisher, the same kind (`15129` or `35129`) and, for `35129`, the same
`d` tag, with a higher `created_at`. Equal timestamps are ordered as
[NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) orders
replaceable events. A snapshot (`5129`) is never updated.

The runtime shares and gets updates proactively, with no napplet involved:

| Direction | Runtime behavior |
|-----------|------------------|
| Share | After it installs a newer version of a napplet the user has installed, the runtime MAY publish that manifest event into neighborhoods as an ordinary neighborhood event. It MUST then make that version's files fetchable through those neighborhoods' addresses. It MUST NOT make other files fetchable this way. |
| Get | On receiving, in a neighborhood, a manifest that is an update of a napplet the user has installed, the runtime MAY fetch its files through that neighborhood, verify them, and install it. Grants follow the runtime's usual rules for a new version. Once installed, it MAY share it onward. |

- Sharing and getting are separate user choices per neighborhood. Neither is
  negotiated with peers.
- An update may be shared into neighborhoods it did not arrive through. This is
  an exception to segregation (see Shell Behavior).
- A shared manifest travels like any neighborhood event. Peers that don't get
  updates still keep and pass it on by their own policy.
- A napplet reads these manifests like any event in a neighborhood. An app
  store can list the napplets held around the user, and check a listing's
  files with `resource.bytes` on that neighborhood's address.
- Runtime-specific updates (for example the runtime's own release) MAY travel
  the same way. They are outside this NAP; peers that don't know them treat
  them as ordinary events.

## Wire Protocol

`neighbor.*` messages use the [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) wire format (`{ "type": "domain.action", ...payload }`).

| Type | Direction | Payload fields |
|------|-----------|----------------|
| `neighbor.info` | napplet -> shell | `id` |
| `neighbor.info.result` | shell -> napplet | `id`, `info`?, `error`? |
| `neighbor.list` | napplet -> shell | `id` |
| `neighbor.list.result` | shell -> napplet | `id`, `neighborhoods`?, `error`? |
| `neighbor.peers` | napplet -> shell | `id`, `neighborhood` |
| `neighbor.peers.result` | shell -> napplet | `id`, `peers`?, `error`? |
| `neighbor.create` | napplet -> shell | `id`, `request` |
| `neighbor.create.result` | shell -> napplet | `id`, `neighborhood`?, `error`? |
| `neighbor.invite` | napplet -> shell | `id`, `neighborhood`, `candidates`? |
| `neighbor.invite.result` | shell -> napplet | `id`, `result`?, `error`? |
| `neighbor.leave` | napplet -> shell | `id`, `neighborhood` |
| `neighbor.leave.result` | shell -> napplet | `id`, `error`? |
| `neighbor.setOffer` | napplet -> shell | `id`, `neighborhood`, `offer` |
| `neighbor.setOffer.result` | shell -> napplet | `id`, `offer`?, `error`? |
| `neighbor.mute` | napplet -> shell | `id`, `neighborhood`, `author`, `muted` |
| `neighbor.mute.result` | shell -> napplet | `id`, `error`? |
| `neighbor.event` | shell -> napplet | `event` (`NeighborEvent`) |

### Examples

**List, then read one neighborhood:**
```
-> { "type": "neighbor.list", "id": "n1" }
<- { "type": "neighbor.list.result", "id": "n1", "neighborhoods": [
     { "id": "h_2c", "name": "Household", "autoAccept": false, "peers": 3,
       "reachable": 2, "address": "neighborhood://h_2c" } ] }
-> { "type": "relay.subscribe", "id": "r1", "subId": "s1",
     "filters": [{ "kinds": [1], "limit": 50 }], "relay": "neighborhood://h_2c" }
```

**Join an auto-accepted neighborhood:**
```
-> { "type": "neighbor.create", "id": "n2",
     "request": { "name": "Lowlands 2027", "autoAccept": true } }
<- { "type": "neighbor.create.result", "id": "n2", "neighborhood": {
     "id": "h_91", "name": "Lowlands 2027", "autoAccept": true, "peers": 0,
     "reachable": 0, "address": "neighborhood://h_91" } }
```

**Peer change:**
```
<- { "type": "neighbor.event", "event": { "type": "peer",
     "neighborhood": "h_2c", "peer": "p_7f", "change": "reachable" } }
```

The address strings above are illustrative. They are not a format.

### Error Handling

Result messages carry `error` on failure. Every other field is then undefined.

| Error | Meaning |
|-------|---------|
| `"unsupported"` | The runtime does not offer this operation (see `info.features`). |
| `"denied"` | Not granted, or refused by policy. |
| `"cancelled"` | The user declined. |
| `"not found"` | Unknown neighborhood or peer id. |
| `"invalid"` | Malformed request: a required field missing, or a field of the wrong type. |

## Shell Behavior

**Requests**
- The shell MUST respond to every request with a result message carrying the
  same `id`.

**Visibility**
- Neighborhoods are not tied to napplets. A napplet granted the `neighbor`
  domain sees every neighborhood the user carries, and the peers in those,
  under its own ids and addresses.
- Revoking the `neighbor` grant, or leaving a neighborhood, MUST end the
  napplet's work on the affected addresses. Subscriptions end with the owning
  domain's close message and reason `"revoked"`. Other pending requests fail as
  the owning domain defines, and the shell MUST NOT report success for them
  afterwards. What already reached a peer cannot be taken back.

**Identifiers**
- `Neighborhood.id`, `Peer.id` and the addresses MUST be opaque and minted per
  napplet.
- They SHOULD stay stable for that napplet across restarts, except `nearby`
  peer ids.
- The shell MUST NOT expose the keys or transport addresses it uses to reach a
  peer.

**Addresses**
- A runtime that offers `neighbor` and a consuming domain MUST accept, in that
  domain, the valid addresses it minted for the calling napplet. It MUST refuse
  them from any other napplet.
- An address is valid while the napplet holds the `neighbor` grant, the user
  carries the neighborhood and, for a peer address, that peer carries it too.
  The shell MUST check this on every use, not only when it mints the address.
- A consuming domain that validates URLs (for example `relay` requiring
  `ws:`/`wss:`) MUST accept the `neighborhood:` scheme for addresses this
  runtime minted.
- Traffic to an address MUST go only to endpoints that peers carrying that
  neighborhood (or that one peer) declared for it. It MUST NOT also go to the
  user's own relays, or anywhere else, as a side effect of the address. What a
  peer does with traffic it received is outside the shell's control.
- A subscription on a neighborhood address MUST return only events that
  arrived through, or were published into, that neighborhood.
- A blob fetch through an address MUST verify the SHA-256 before delivery.
- The shell MUST NOT put an address into any event it signs or carries,
  including relay hints in tags. Addresses are local to the napplet.

**Segregation**
- The shell MUST NOT, by its own action, make an event or blob received in one
  neighborhood available through another neighborhood's address, or through
  the user's own relays.
- One exception: with `napplet-updates`, the manifest and files of a version the
  runtime verified and installed MAY be shared into any neighborhood where the
  user chose sharing. Nothing else received with it may.
- The same event received in two neighborhoods is available through both.
- Segregation bounds what the shell does on its own. It is not a privacy
  guarantee (see Security Considerations).

**Requests to the user**
- `create`, `invite`, `leave` and any `setOffer` that widens access MUST be
  confirmed by the user.
- The user MAY pre-authorize a napplet they chose as their neighborhood
  manager.

**Events and limits**
- The shell SHOULD coalesce `neighbor.event` deliveries. It MAY rate-limit
  them.
- `peers`, `reachable`, `link` and `services` are reports, not promises. A
  napplet MUST tolerate an address that reaches nobody.
- The shell MAY enforce ACL checks on `neighbor` capabilities.

## Non-Goals

- **Membership.** There are no members, only the user's own peers. No
  operation returns, or promises, who a neighborhood reaches.
- **Removing someone.** There is no authority. The user may stop carrying a
  neighborhood with a peer, leave, or mute an author.
- **Delivery guarantees.** Addresses are best effort over whatever the runtime
  carries them on.
- **Reach controls.** How far traffic travels is runtime policy, not napplet
  input. Two runtimes may reach differently for the same publish.
- **The peering protocol.** How runtimes set up connections and carry
  neighborhoods between them is outside this NAP.
- **Live sessions.** Real-time connections between peers belong to the
  `webrtc` domain. A napplet can use a neighborhood to find people who want to
  connect (for example by publishing an invitation event into it) and then
  open a session through `webrtc`. This NAP does not route sessions.
- **Media.** Voice and video are not part of this interface.

## Security Considerations

- **No expectation of privacy.** A neighborhood is a propagation path for
  ordinary Nostr events, not a private space. Events are signed by their
  author, may be authored by anyone, and may be passed on, bridged or published
  by any peer. Anonymity is not a goal.
- **Re-sharing is permitted.** A peer holds what they received and may pass it
  on, including outside the neighborhood. This is how events travel offline
  and spread.
- **Bridging is permitted.** A napplet can repost from one neighborhood into
  another. Segregation constrains the shell, not the napplet. Grant UI SHOULD
  say that a napplet with `neighbor` sees all of the user's neighborhoods.
- **Social map.** Which neighborhoods the user carries, and with which peers,
  maps their social life, and every napplet with `neighbor` sees it. Ids are
  per napplet, so two napplets cannot correlate them.
- **Presence.** `reachable` and `link` reveal that peers are reachable, and
  how. With the proximity extension they reveal physical closeness.
- **Untrusted input.** Anyone can author events that reach a neighborhood. A
  napplet MUST treat event content as untrusted.
- **Acting as the user.** Publishing to an address signs as the user, as in
  `relay`. Management operations change who the user is connected to; this is
  why they need confirmation.
- **Addresses are capabilities.** A leaked address is inert: it is per napplet,
  and refused for any other napplet.

## Implementations

- [Myco](https://github.com/Origami74/myco) (Android).

## Changelog

- `7698892` - Introduced NAP-NEIGHBOR draft: neighborhood membership, opaque `neighborhood:` addresses consumed by `relay`, `outbox`, `resource`, `upload` and `webrtc`, and an optional proximity extension. Supersedes NAP-MESH (#122).
- `ef04953` - Dropped Nearby anonymity requirements (pubkey disclosure, mandatory id rotation); stated no expectation of privacy and that members may re-share events anywhere; forbade the shell from putting addresses into events.
- `5fc9f63` - Reframed neighborhoods as propagation channels carried over the user's own peer connections: no membership, founders or invite rights. Renamed `members` to `peers` and `Member` to `Peer` (no `pubkey`); added `public` neighborhoods and kinds `private`/`public`/`nearby`; `mute` takes an author key; addresses may reach endpoints peers declare anywhere, not only the runtime's own network.
- `f4f34ec` - Removed WebRTC: dropped `serve`/`unserve`, `Neighborhood.room`, `Peer.direct`, `Offer.sessions` and the `webrtc` dependency. Live sessions are left to the `webrtc` domain; neighborhoods only help napplets find who to connect to.
- `ff3ff99` - Renamed neighborhood kinds `private`/`public` to `unlisted`/`named` (and the `public` feature to `named`): an id can be passed on by anyone, so neither kind is private.
- `c5d7c9e` - Removed neighborhood kinds. Added `autoAccept`: auto-accepted neighborhoods are joined by name and take new peers without asking; others are new on create even if the name repeats. `nearby` is the auto-accepted neighborhood of that name; dropped the `named` feature.
- `a0ad196` - Added `Offer.blobOwn`, the blob counterpart of `relayOwn`, and defined `blobRead`/`blobWrite`.
- `e4acef9` - Allowed the shell to grant `nearby` without asking, shown and revocable.
- `a52447d` - `Peer.name` may come from the peer itself when the user has not named them.
- `382c0f5` - Added the `"invalid"` error for malformed requests, as NAP-NAVIGATION (#126) names it.
- `ed2977d` - Added the optional `napplet-updates` extension: the runtime shares newer manifests of installed napplets into neighborhoods with that version's files, and gets them, each a separate user choice per neighborhood. Neighborhoods are no longer granted per napplet: a napplet with `neighbor` sees all of them, under its own ids.
- `cd7efab` - Addresses work only while the `neighbor` grant and the neighborhood last, checked on every use. Defined which manifest is an update, and allowed installed updates to cross neighborhoods where the user chose sharing. Revoked requests other than subscriptions fail as their own domain defines.
