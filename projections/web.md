Napplet web projection
======================

This document defines the `napplet` protocol for web applets.
[NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) defines the signed
manifest, artifact verification, sandbox, protocol selection and lifetime of the
private port. This projection defines the Napplet interface on that port and the
Napplet tags used for publishing and discovery. Each [NAP](../README.md#interfaces-and-conventions)
defines the operations and messages of one domain.

An omitted `T` tag and an explicit `["T", "napplet"]` select the same
protocol. For the same artifact and `d` tag, the two forms have identical
identity and grant scope. A publisher can keep the original signed event and
HTML unchanged. A shell MUST apply this projection only when the verified
manifest selects `napplet`.

## Domain surfacing

Before any napplet script runs, including classic scripts, modules and
development wrappers, the shell MUST inject `window.napplet`. Apart from the
sandbox protections required by [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303),
the shell MUST limit runtime injection to that namespace. The namespace MUST
contain only the domain objects the shell exposes to this napplet.

The presence of `window.napplet.<domain>` means the domain is available.
For example, a napplet checks `window.napplet.theme` before requesting a
theme. If a domain is absent, the napplet MUST degrade gracefully or stop
using it. Discovery requires no `shell` domain or readiness exchange.
[NAP-SHELL](../naps/NAP-SHELL.md) defines its own optional environment delivery.

Presence alone says nothing about supported versions or operations. A domain
that needs compatibility checks, version negotiation or diagnostics MUST
define them in its own NAP.

## Message delivery

The shell's bootstrap sends the single `napplet.hello` handoff defined by
[NIP-5D](https://github.com/nostr-protocol/nips/pull/2303). The shell checks
`MessageEvent.source` on that window message. All NAP messages in both
directions MUST use the private `MessagePort` bound to the verified document.
The bootstrap MUST keep its end of the port inaccessible to napplet code.

Every NAP message on this port MUST be a JSON object with a string `type` in
[`domain.action` form](../README.md#message-format). The other fields are the
payload defined by the owning NAP. The binding sends the object itself over
the port. It needs no additional wrapper, protocol field or serialization to
a JSON string. Receivers MUST silently ignore unrecognized message types.

For example, a napplet can read the current theme and later receive an update.
The shell is on the right. Only the request and its result share an `id`.

```text
-> { "type": "theme.get", "id": "t1" }
<- { "type": "theme.get.result", "id": "t1", "theme": { "colors": { "background": "#ffffff", "text": "#333333", "primary": "#0066cc" } } }
<- { "type": "theme.changed", "theme": { "colors": { "background": "#0d1117", "text": "#c9d1d9", "primary": "#58a6ff" } } }
```

## Convention URI binding

A developer MAY pass
`napplet:<archetype>/<intent>[...?params]` to a `window.napplet.*` operation that
accepts a convention URI. Before sending, the web binding:

1. extracts any NAP-INTENT handler fragment into `handlerHint` as specified below,
2. removes the query from the stable convention identity,
3. percent-decodes each unique `name=value` pair as text, and
4. places those pairs in the operation's payload object.

The binding MUST NOT coerce scalar types or apply form-encoding semantics: `+`
is a literal plus sign. It MUST reject malformed percent-encoding,
repeated names, and a query combined with an explicit payload before sending a
message. The shell receives normalized identity and payload fields. Routing and
handler resolution use exact equality over the queryless, fragment-free identity.

### Intent handler fragment

The URI form of `window.napplet.intent.invoke` additionally accepts:

```text
napplet:<archetype>/<intent>[?params][#<naddr>]
```

The web binding MUST implement the normalization and validation in
[NAP-INTENT](../naps/NAP-INTENT.md#convention-uri-normalization). It decodes the
bare `naddr` into `request.handlerHint.address` and optional
`request.handlerHint.relays` before sending. The raw fragment MUST NOT
appear in the wire convention or payload. A queryless invocation MAY combine
the fragment with an explicit structured payload.

The fragment is a recommendation, not an explicit handler selection. The shell
applies NAP-INTENT's user-default precedence, discovery policy, and fallback.
Every other convention-URI operation, including NAP-INC, MUST reject fragments.

## Manifest declarations

A napplet MAY add the following tags to a snapshot (`5129`), root (`15129`)
or named (`35129`) manifest. All four tags may repeat. They describe the
napplet and MUST NOT widen its grants.

| Tag | Meaning |
|-----|---------|
| `["z", "<archetype>"]` | A role the napplet advertises |
| `["i", "<intent>", "<param>", ...]` | An accepted convention and its advertised parameter names |
| `["R", "<domain>"]` | A domain needed for full functionality |
| `["O", "<domain>"]` | An optional integration |

This named napplet needs `relay`, can use `theme` if available and advertises
two feed intents. It uses the default protocol.

```jsonc
{
  "kind": 35129,
  "content": "A feed viewer and editor hosted on Nostr",
  "tags": [
    ["d", "my-napplet"],
    ["x", "186ea5fd14e88fd1ac49351759e7ab906fa94892002b60bf7f5a428f28ca1c99"],
    ["z", "feed"],
    ["i", "napplet:feed/open"],
    ["i", "napplet:feed/edit", "filters", "relays"],
    ["R", "relay"],
    ["O", "theme"],
    ["icon", "ae7a3bd1a3fa9d824d0e64a6f57fe6cb4dd80c423786b6a2ecb94d587c94c75a", "image/png"],
    ["server", "https://blossom.example.com"],
    ["title", "My Napplet"],
    ["source", "https://github.com/example/my-napplet"]
  ]
  // id, pubkey, created_at, sig omitted
}
```

### Archetypes and intents

A `z` tag describes what a napplet does. Archetype names need no registration.
Each `i` names a stable, queryless, fragment-free convention such as
`napplet:feed/edit`, followed by its parameter names in order.
[NAP-INTENT](../naps/NAP-INTENT.md#manifest-catalog-contract) defines how
these advertisements become dispatch contracts. A napplet with no such tags
remains valid and cannot be addressed by archetype. Advertisements are
untrusted routing hints. A catalog MUST NOT interpret tags on a manifest for
a different protocol as Napplet advertisements.

### Required and optional capabilities

Each `R` or `O` names one bare domain such as `relay`. Spec IDs such as
`NAP-RELAY` do not name domains. With no `R` tags the required set is empty.
At load, the shell checks the complete `R` set against the domains it can
expose to this napplet. If any are missing, the shell SHOULD reject the
napplet or warn that full functionality is unavailable. Missing `O` domains
MUST NOT by themselves prevent loading.

Neither list determines which domains the shell exposes. The shell applies
its own policy and the napplet checks [domain presence](#domain-surfacing).

## Shell handlers

For a matching [NIP-89](https://github.com/nostr-protocol/nips/blob/master/89.md)
handler (kind `31990`), each `["N", "<domain>"]` advertises one bare domain
the shell can expose. A handler can have zero or more `N` tags. As on a
manifest, an absent `T` selects `napplet`. Match the manifest kind and protocol
before comparing domains.

This shell advertises three domains for named and snapshot napplets.

```jsonc
{
  "kind": 31990,
  "content": "{\"name\":\"Example Shell\",\"picture\":\"https://shell.example.com/icon.png\"}",
  "tags": [
    ["d", "7d8a1f"],
    ["k", "35129"],
    ["k", "5129"],
    ["N", "relay"],
    ["N", "storage"],
    ["N", "theme"],
    ["web", "https://shell.example.com/open/<bech32>", "naddr"],
    ["web", "https://shell.example.com/open/<bech32>", "nevent"]
  ]
  // id, pubkey, created_at, sig omitted
}
```

A handler advertises full support when the manifest's complete `R` set is a
subset of its `N` set. The example matches the feed viewer even if `theme` is
unavailable. The shell still checks what it can expose to that napplet at
load. Handler events MUST NOT grant access, replace those checks or affect
verification. A missing or malformed handler MUST NOT block a launch in a
shell the user has already opened.

### Relay filters

The single-letter `R`, `O` and `N` tags are indexable with
[NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) filters
`#R`, `#O` and `#N`. When using `#N`, clients MUST check the complete `R`
set against each handler's `N` set locally. Do not rely on `#T` alone to find
napplets or shells. It misses untagged events.

Relays supporting the [proposed NIP-91 intersection filters](https://github.com/nostr-protocol/nips/pull/2252)
can also use `&R`, `&O` and `&N` with the corresponding `#R`, `#O` and `#N`
fallback filters required by that proposal. For example, a napplet requiring
both `relay` and `storage` can look for handlers advertising both.

```json
["REQ", "shells", { "kinds": [31990], "#k": ["35129"], "&N": ["relay", "storage"] }]
```

The inverse search differs. A shell offering `relay` and `theme` that searches
for `&R: ["relay", "theme"]` misses napplets requiring only `relay` and can
find napplets requiring a third domain. Clients MUST inspect the complete
`R` set locally. Optional integrations never constrain this match.

## HTML metadata for publishing

Publishing tools SHOULD preserve descriptive metadata in the artifact's
`head` so they can recover it when the manifest is unavailable.

| Manifest field | HTML representation |
|----------------|---------------------|
| `title` tag | `<title>My Napplet</title>` |
| event `content` | `<meta name="description" content="A feed viewer">` |
| `d` tag (`35129` only) | `<meta name="napplet-id" content="my-napplet">` |
| `z` tags | `<meta name="napplet-archetype" content="feed">` |
| `i` tags | `<meta name="napplet-intent" content="napplet:feed/edit filters relays">` |
| `R` tags | `<meta name="napplet-requires" content="relay storage">` |
| `O` tags | `<meta name="napplet-optional" content="theme">` |
| `icon` tag | `<link rel="icon" href="data:image/png;base64,..." type="image/png">` |
| `source` tag | `<meta name="napplet-source" content="https://github.com/example/my-napplet">` |
| `server` tags | `<meta name="napplet-server" content="https://blossom.example.com">` |
| `a` tag (`5129` only) | `<meta name="napplet-parent" content="35129:PUBLIC_KEY:PARENT_D_TAG">` |
| `A` tag (`5129` only) | `<meta name="napplet-root" content="35129:PUBLIC_KEY:ROOT_D_TAG">` |

Repeat `napplet-archetype`, `napplet-intent` and `napplet-server` elements
for multiple tags. Each intent contains the stable convention identity
followed by advertised parameter names, separated by ASCII whitespace.
Capability lists contain whitespace-separated bare domains, yielding one
`R` or `O` per domain. Missing elements supply no declarations. The manifest's
cardinality and kind restrictions still apply.

Icon links SHOULD use data URLs to keep the artifact self-contained.
Publishers hash the decoded image bytes, use a MIME type accepted by
[NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) and publish those
same bytes to the declared Blossom servers.

The artifact's own `x` hash and event signing fields are not embedded.
Publishers MUST finalize embedded metadata before computing `x`. Runtimes
MUST NOT require embedded metadata or let it override the signed manifest
or runtime domain availability.

## Identity & trust

The shell applies per-napplet policy to the authenticated document. It MUST
accept NAP traffic only on that document's live port. Reloads and replacement
documents inherit no port, identity, grants or sessions. The shell follows
[NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) for verification,
isolation and revocation. A napplet's identity is distinct from the user
identity exposed by [NAP-IDENTITY](../naps/NAP-IDENTITY.md).

Storage isolation, relay access control and access checks belong to the
respective NAPs. The shell mediates privileged operations. It MUST NOT expose
signing keys, wallet credentials, `window.nostr` or signing or encryption
primitives to a napplet. Napplets are intended to produce cleartext. Where a
NAP offers encryption, the napplet supplies plaintext and the shell encrypts it.

Napplets SHOULD NOT implement encryption themselves. Shells SHOULD NOT sign
or broadcast napplet-supplied content they have reason to believe is
ciphertext. A napplet can disguise ciphertext as ordinary text. Detection is
heuristic and MAY be delegated to third parties that analyze napplet code.

## References

- [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303) defines the web applet host.
- The [registry](../README.md) lists domain contracts and their dependencies.
