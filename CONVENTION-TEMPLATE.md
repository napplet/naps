napplet:{archetype}/{intent} Convention
=======================================

{Title}
-------

`draft`

**Convention:** `napplet:{archetype}/{intent}`
**Invocation:** `napplet:{archetype}/{intent}[...?params]`
**Depends:** {omit when carrier-independent; otherwise list semantic capability dependencies by domain}
- {e.g. `relay` when behavior calls `relay.query`; `inc` and `intent` are carriers, not dependencies}

The archetype is a role name shared by producers and consumers. It requires no
registry entry or maintainer approval.

## Description

{One paragraph: what message semantics this convention defines and for what purpose. Describe the coordination pattern between napplets.}

## Payload

Messages follow the carrier used by the caller and handler. When delivered over
NAP-INC or a projection wire, envelopes use `domain.action` form. This convention
defines the semantic meaning of the payload content.

The convention identity is queryless and fragment-free. Invocation query parameters are shallow
payload sugar: the runtime binding percent-decodes unique `name=value` pairs as
text payload fields without scalar coercion. This convention MUST name every
supported query field. Structured or non-text data uses the explicit payload.

NAP-INTENT URI invocations MAY append `#<naddr>` to recommend a handler under
[NAP-INTENT](naps/NAP-INTENT.md). The fragment is shell-only selection metadata,
not a convention field. It MUST NOT appear in payload schemas, advertised
convention identities, or subscriptions. Other carriers reject fragments.

### Schemas

{Define records and enums as tables: field, required, type, and notes.}

## Behavior

{Behavioral requirements for producers and consumers.}

## Discovery

Napplets discover the stable, queryless and fragment-free convention identity through handler
metadata, usually:

```
["z", "{archetype}"]
["i", "napplet:{archetype}/{intent}", "{param}", ...]
```

or through `intent.available()` candidate `contracts` and `conventions`.
Trailing `i` values advertise parameter names, not types or values. The [web projection](projections/web.md#manifest-declarations)
defines these tags on a [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)
manifest.

## Implementations

- {links to implementations}
