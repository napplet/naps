NAP-LAUNCH
==========

User-Confirmed Napplet Launch
-----------------------------

`draft`

**NAP ID:** NAP-LAUNCH
**Domain:** `launch`
**Web binding ([NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)):** `window.napplet.launch`; domain presence signals availability.

## Description

NAP-LAUNCH lets a napplet ask the shell to show the user one specific napplet,
named by its address. The shell finds and verifies that napplet and presents its
own listing for it. The user decides whether to open, play or install it, or to
do nothing. An app catalog uses this for the napplet a user tapped, installed or
not.

The napplet proposes; the user chooses. The napplet learns only that the shell
took the request, never what the user did with it.

This is not [NAP-INTENT](NAP-INTENT.md), which picks a handler for a role and
delivers data to it. A launch has no role and carries no data.

## API Surface

| Operation | Parameters | Result | Wire |
|-----------|------------|--------|------|
| `open` | `target` (`LaunchTarget`) | `LaunchResult` | `launch.open` / `launch.open.result` |

### Schemas

`LaunchTarget` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `address` | yes | text | Coordinate of a napplet manifest, `<kind>:<pubkey>:<d>`. |
| `relays` | no | list of text | Relay URLs where the manifest may be found. Hints only. |

`address` names a [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)
manifest of kind `35129` with a non-empty `d`, or kind `15129` with an empty
`d`. The pubkey is exactly 64 lowercase hex digits. `d` is opaque and
case-sensitive. A snapshot (kind `5129`) has no coordinate and cannot be a
target.

`LaunchResult` fields:

| Field | Required | Type | Notes |
|-------|----------|------|-------|
| `ok` | yes | boolean | Whether the shell agreed to present the target. |
| `error` | no | text | `"invalid target"` or `"denied"`. Present exactly when `ok` is false. |

**`open(target)`** — Asks the shell to present `target` to the user. `ok: true`
means only that the shell took the request. It does not mean that the napplet
exists, is installed, or was opened.

## Wire Protocol

`launch.*` messages use the [NIP-5D](https://github.com/nostr-protocol/nips/pull/2303)
wire format (`{ "type": "domain.action", ...payload }`).

| Type | Direction | Payload fields |
|------|-----------|----------------|
| `launch.open` | napplet -> shell | `id`, `target` |
| `launch.open.result` | shell -> napplet | `id`, `ok`, `error`? |

Key design notes:

- `id` correlates the request and result.
- The result comes before the shell looks the target up, and is the only
  message the napplet receives about the request.

### Examples

**Show a napplet:**

```
-> {
     "type": "launch.open",
     "id": "l1",
     "target": {
       "address": "35129:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa:chess",
       "relays": ["wss://relay.example.com"]
     }
   }
<- { "type": "launch.open.result", "id": "l1", "ok": true }
```

The shell shows the listing for `chess`. Whether the user opens it, installs it
or closes the listing, the napplet hears nothing more.

**Not a napplet address:**

```
-> { "type": "launch.open", "id": "l2", "target": { "address": "chess" } }
<- { "type": "launch.open.result", "id": "l2", "ok": false, "error": "invalid target" }
```

**Too many requests:**

```
<- { "type": "launch.open.result", "id": "l3", "ok": false, "error": "denied" }
```

### Error Handling

| Error | When |
|-------|------|
| `"invalid target"` | `target` is missing or malformed. |
| `"denied"` | The shell will not take requests from this napplet now: by policy, by user choice, or because of rate limits. |

Everything after `ok: true` is between the shell and the user. A target that is
missing, invalid or blocked is reported to the user, not to the napplet.

## Shell Behavior

Taking the request:

- The shell MUST answer every request with one result carrying the same `id`.
- The shell MUST answer before looking up the target. The result MUST NOT depend
  on whether the target exists, is installed, or is blocked.

Presenting the target:

- The shell MUST resolve only the manifest at exactly `target.address`, and MUST
  verify its signature and coordinate before presenting it as that napplet.
- The shell MUST present the target on a surface the napplet cannot draw on or
  control. It MUST identify the target, its publisher, and the napplet that
  asked.
- The shell offers the actions it supports, such as open, play without
  installing, or install. It need not support them all. When it supports none
  for the target, it tells the user so.
- The shell MAY also show alternatives. It MUST NOT present one as the target.

Acting on it:

- The shell MUST NOT open, play or install anything until the user chooses that
  action for this request. An earlier choice, a user default, or the target
  already being installed does not replace it.
- The shell's ordinary installation, artifact verification and execution rules
  still apply.
- A launch MUST NOT grant capabilities, change user defaults, or pass data to
  the target, including which napplet asked.

After `ok: true` the request no longer belongs to the napplet. The shell MAY
continue it if that napplet closes.

## Security Considerations

- **Launching is its own permission.** Declaring `launch` is not a grant. A
  calculator has no reason to hold it. The shell MUST let the user refuse
  `launch` to a napplet without affecting its other capabilities.
- **The napplet is not trusted about the user.** A claim that the user tapped a
  listing proves nothing. Only the choice made in the shell counts.
- **Prompts can be abused.** The shell SHOULD rate-limit requests, SHOULD present
  at most one at a time per napplet, and SHOULD let the user silence a napplet
  from the listing.
- **Lookups can leak data.** A napplet without network access could hide data in
  `address` and name its own relay in `relays`. The shell MUST NOT contact a
  relay it knows only from `relays` unless the user agrees to it.
- **Listings can deceive.** Names, icons and descriptions come from the
  publisher. A verified signature proves who published a napplet, not that it is
  safe or is the one the user had in mind.
- **Behavior can hint at the choice.** Losing focus, or being closed, may tell the
  napplet that the user acted. The shell SHOULD present every request the same
  way, installed or not.

## Implementations

- (none yet)

## Changelog

- `bbf74dd` - Introduced NAP-LAUNCH: a napplet asks the shell to present one named napplet, and the user decides what happens.
