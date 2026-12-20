WASM projection
===============

`draft` · experimental · `napplet-wasm/1`

A napplet ships as one self-contained WebAssembly module. The runtime binds
each instance to a verified artifact, exchanges [NAP](../README.md#glossary)
messages through a small application binary interface (ABI), and optionally
presents pixels drawn by the guest. The shell mediates every capability.
Existing shells can reuse their domain handlers, policy and routing.

This draft builds on the [WASM design research](https://github.com/napplet/naps/pull/132).
The same module, manifest and ABI work on native and Web hosts. Each NAP
keeps its own message schemas and authorization rules. A host supporting
only headless guests can implement the projection without a display system.

## Artifact and identity

**A WebAssembly file alone is insufficient to authorize execution.** A
distributed manifest MUST be a signed [Nostr event](https://github.com/nostr-protocol/nips/blob/master/01.md)
using the [file metadata](https://github.com/nostr-protocol/nips/blob/master/94.md)
kind `1063`. This projection treats the event as a snapshot. `created_at` is
a nonnegative integer count of Unix seconds, at most 2⁵³ − 1. `content` is
a nonblank description. The standard event fields in compact UTF-8 JSON MUST
fit in 256 KiB. Tags are nonempty lists of text. Each row below is one
two-element tag, exactly once except where marked repeatable.

| Name | Value |
|------|-------|
| `projection` | `napplet-wasm/1` |
| `m` | `application/wasm` |
| `url` | Absolute HTTPS URL without credentials, whitespace or backslashes |
| `x` | SHA-256 of all module bytes, 64 lowercase hex digits |
| `ox` | Same as `x`. Transforming the module changes its identity. |
| `size` | Exact byte count, decimal without leading zeroes, at most 16 MiB |
| `title` | Nonblank text |
| `surface` | `none` (headless) or `rgba8` |
| `R` · repeatable | One required domain |
| `O` · repeatable | One optional domain |

Each bare domain MUST match `^[a-z][a-z0-9-]*$` and occur at most once across
both lists. Either list may be empty. Additional descriptive tags grant no
authority. The file's `i` tag retains its file metadata meaning. It does not
advertise an [intent handler](../naps/NAP-INTENT.md#manifest-catalog-contract).

The shell MUST verify the event ID and signature, then check the exact bytes
against `size` and `x`. It MUST bind the publisher, event ID and artifact hash
to a fresh authenticated endpoint for each instance. It MUST execute only the
verified bytes and use only verified metadata. No URL, title, `d` tag, guest
field or [user identity](../naps/NAP-IDENTITY.md) authenticates the endpoint.

A shell MAY explicitly install a local bundle from trusted packaging. The
package MUST provide the manifest template and an independently trusted
artifact hash. The template omits `id`, `pubkey` and `sig`, and MAY omit `url`.
The shell MUST check both hashes against the bytes and keep local identities
scoped by hash, separate from signed publishers. It MUST NOT retry failed
verification as a local install or infer the projection from a filename.

## Admission and discovery

Before instantiation the runtime MUST reject an invalid manifest or module,
unsupported projection version, incompatible ABI or unavailable surface.
It MUST expose only domains declared in `R` or `O` whose contracts it can
honor for this endpoint under shell policy, including required dependencies.
It MUST refuse the load if any `R` is unavailable. An unavailable `O` alone
MUST NOT block loading.

The boot list and `has` report exactly this set for the instance's lifetime.
Changing the set requires a new instance. Neither declaration nor exposure
grants permission. The shell MUST enforce the owning NAP's authorization and
revocation rules even when a guest has cached availability.

Discovery works without [NAP-SHELL](../naps/NAP-SHELL.md). If `shell` is
exposed, the binding installs its receiver, automatically queues `shell.ready`
once and retains the first valid `shell.init` for local calls and callbacks.
A guest-submitted `shell.ready` then returns status `2`. The binding MUST NOT
gate boot or other domains on the exchange.

## Module and memory

The runtime MUST isolate each instance and enforce startup and per-delivery
deadlines. It MUST be able to stop a noncooperative guest independently,
for example by interrupting its engine or terminating its process. It supplies
only the imports below. The guest has no accompanying script, ambient host
objects, filesystem, network, signing keys or wallet credentials. The runtime
owns clocks, input routing and execution limits.

The guest MUST be a valid [core WebAssembly module](https://webassembly.github.io/spec/core/syntax/modules.html)
(binary version 1) without a start section. Its type section permits only
direct function declarations (`0x60`) with single-byte `i32`, `i64`, `f32`,
`f64`, `v128`, `funcref` or `externref` value types. It MAY define one
`funcref` table (`0x70`, no explicit initializer) and MUST define exactly one
linear memory. Both use unshared 32-bit limits with explicit maxima, capped
at 65,536 table entries and 1,024 memory pages of 64 KiB each.

All ABI parameters and results below are `i32`. Addresses and lengths are
unsigned byte offsets and counts. The module MUST export the following memory
and two locally defined functions. The runtime ignores other exports.

| Export | Result | Purpose |
|--------|--------|---------|
| `memory` | memory | The guest's linear memory |
| `napplet_alloc(len)` | pointer | Reserve a writable range for one delivery |
| `napplet_receive(kind, ptr, len)` | none | Consume that delivery |

The runtime serializes deliveries. For each, it calls `napplet_alloc`, copies
one complete encoded item into the returned range and calls `napplet_receive`.
Address zero is valid. The guest owns and may reuse the allocation after
delivery. If it cannot allocate, it MUST trap. The runtime MUST NOT reenter
the guest or retain guest pointers. It MUST copy accepted outbound data
before returning from an import.

At every copy the runtime MUST use the current memory after any growth,
checking `ptr <= byteLength` and `len <= byteLength - ptr` without wraparound.
Imports during allocation, invalid ranges, traps and timeouts terminate the
instance.

### Imports

A guest MAY import each function once from `napplet_v1`. No other imports are
allowed. Only `rgba8` guests may import the last three functions.

| Import | Input | Result |
|--------|-------|--------|
| `has(ptr, len)` | Bare domain in UTF-8 | 1 if exposed, 0 otherwise, including malformed names |
| `send(ptr, len)` | One encoded NAP envelope | Status |
| `present(ptr, width, height)` | One raw pixel frame | Status |
| `request_frame()` | Request one animation callback | Status |
| `ui(ptr, len)` | One encoded accessibility and input record | Status |

Status `0` accepts a submission for processing. `1` means unavailable, `2`
invalid input and `3` over budget. A rejected submission has no effect.
Acceptance never implies that a domain operation succeeded, a peer acted
or a frame reached the screen. The runtime MUST NOT wait for a domain result,
network I/O or user approval inside an import.

### Deliveries

The runtime MUST deliver boot exactly once before any other item. It queues
results and pushes, including those produced while the guest is running, in
enqueue order per endpoint.

| Kind | Payload |
|------|---------|
| `0` | Boot map with `domains` (distinct list of text), `surface`, `width`, `height`, `scale`, `time`, `unixMs` |
| `1` | One NAP envelope from the runtime |
| `2` | One local surface event, only for `rgba8` |

`time` is monotonic milliseconds from a fixed, host-chosen origin shared by
boot and all surface events for that instance. `unixMs` is the wall clock in
milliseconds since the Unix epoch at boot. A headless guest receives
`width = height = 0` and `scale = 1`.

## Encoded values

Each encoded item is one definite-length [CBOR](https://www.rfc-editor.org/rfc/rfc8949.html)
value, at most 8 MiB, depth 64 and 262,144 items. The root is at depth 1.
Keys and values count as items one level below their container. A tag and
its enclosed byte string count separately, at successive depths.
Exceeding these limits returns status `3` on submission. Trailing data, invalid
UTF-8, duplicate keys and values outside the table return `2`.

| Value | Representation |
|-------|----------------|
| Boolean or null | CBOR false, true or null |
| Number | Integer in ±(2⁵³ − 1) or finite binary16, binary32 or binary64. Preserve negative zero. |
| Text | UTF-8, preserving every scalar including an initial byte order mark |
| List | Ordered array of supported values |
| Record | Unordered map with unique text keys, compared exactly without normalization |
| Bytes | Untagged byte string, distinct from a typed array |
| Typed array | [RFC 8746](https://www.rfc-editor.org/rfc/rfc8746.html) tag over a byte string as below |

Typed arrays use tags `64` (unsigned 8), `68` (clamped unsigned 8), `72`
(signed 8), `69`/`77` (unsigned/signed 16), `70`/`78` (unsigned/signed 32)
and `85`/`86` (float 32/64). Multi-byte elements are little-endian. The byte
length MUST be a multiple of the element width. Preserve the tag and all bits,
including floating-point bit patterns. Missing fields remain absent. A domain
that specifies an encoding such as base64 text keeps that encoding.

## NAP messages

`send` and kind `1` carry the owning contract's map unchanged. Its `type`
is a bare domain followed by one or more dot-separated segments matching
`[A-Za-z0-9_-]+`. For a non-map or invalid `type`, `send` returns `2`. For an
unexposed domain it returns `1`. Neither reaches dispatch.

The runtime MUST validate the direction and fields under the owning contract,
scope request IDs and handles to their authenticated owner, and preserve
the contract's results, errors, pushes and fire-and-forget behavior.

Guest bindings normalize convention URIs **before** `send` under
[NAP-INC](../naps/NAP-INC.md#convention-uri-transposition) and
[NAP-INTENT](../naps/NAP-INTENT.md#convention-uri-normalization).
Only intent invocation accepts a handler fragment. The runtime MUST validate
the normalized wire form even when a guest bypasses a helper. Routers compare
stable identities by exact equality.

For [INC payloads](../naps/NAP-INC.md#payloads), the binding MUST reject
excluded values and oversized topic payloads before emission. A bridge between
projections MUST preserve value equality for every recipient. The shell MUST
apply [channel management](../naps/NAP-INC.md#channel-management), including
authorization at open, retention of unclaimed deliveries and terminal records,
and per-channel closure with a reason when limits prevent delivery.

## Guest-drawn surface

The guest decides layout, styling, text, controls and animation. The runtime
confines drawing to the assigned viewport and mediates input and accessibility.

`width` and `height` are integer viewport dimensions in pixels, each 1–4,096
and at most 4,194,304 pixels in area. `scale` is the positive number of
viewport pixels per logical layout unit, 1 for an unscaled raster. A hidden
viewport may start at 1 × 1. The runtime sends `resize` when dimensions or
scale change.

`present` submits exactly `4 × width × height` bytes of tightly packed,
unpremultiplied sRGB RGBA8, left to right from the top left, row by row.
The same size bounds apply to frames. Invalid dimensions return `2`.
The runtime fits the frame to the entire viewport. It MAY coalesce paints
or limit the guest to one frame
per delivery (additional submissions return `3`). It MUST coalesce outstanding
frame requests into one future `frame` event. It MAY pause animation while
hidden.

`ui` replaces the entire record below. Unknown fields, malformed records and
out-of-range values return `2` without changing the prior record. Labels and
IDs are nonblank plain text. The runtime MUST treat them as data and expose
the name and ordered actions through the host's accessibility facilities.

| Optional field | Meaning when present | Default |
|----------------|----------------------|---------|
| `label` | Accessible name, at most 1,024 UTF-8 bytes | Shell label |
| `cursor` | `default`, `pointer`, `crosshair`, `text`, `grab`, `grabbing`, `ew-resize` or `ns-resize` | `default` |
| `textInput` | Boolean enabling text input and composition | false |
| `actions` | Up to 128 button actions in list order, each with a unique text `id` (at most 128 UTF-8 bytes), `label` as above and optional boolean `disabled` (default false) | Empty list |

Surface events are maps with text `type`, numeric `time` and the fields below.
Modifiers are the booleans `altKey`, `ctrlKey`, `metaKey` and `shiftKey`.
Coordinates `x` and `y` use viewport pixels from its top left, even when the
frame resolution differs. Positive axes point right and down.

| Type | Additional fields |
|------|-------------------|
| `resize` | `width`, `height`, `scale` |
| `frame`, `focus`, `blur` | None |
| `pointerdown`, `pointermove`, `pointerup`, `pointercancel` | `x`, `y`, `pointerId`, `pointerType`, `buttons`, `button`, `pressure`, modifiers |
| `wheel` | `x`, `y`, `deltaX`, `deltaY`, `deltaMode`, modifiers |
| `keydown`, `keyup` | `key`, `code`, `repeat`, modifiers |
| `composition` | `text` (transient composition update) |
| `text` | `text` (committed insertion, delivered once) |
| `action` | `id` of the enabled button the user activated |

Hosts translate platform input to common values.

- Use [Pointer Events](https://www.w3.org/TR/pointerevents3/) identifiers,
  device types, changed button, pressed-button mask and pressure (0–1).
- Wheel deltas are signed numbers. `deltaMode` selects logical units (0),
  lines (1) or pages (2).
- Use [key](https://www.w3.org/TR/uievents-key/) text for the logical key and
  [code](https://www.w3.org/TR/uievents-code/) text for the physical position.
  `repeat` is a boolean. Text insertion travels separately.

The shell MUST restrict pointer and wheel events to the assigned surface
and its captured pointers. Only the focused guest receives keyboard and text
input. The shell sends `text` and `composition` only with `textInput` enabled.
The surface and controls form one focus scope. Activating a button sends only
its action. The shell retains focus traversal and reserved shortcuts.

## Failure and teardown

The runtime MUST bound startup, execution per delivery, queued bytes and
outstanding work under local policy. It MUST report binding failures to
the shell without inventing NAP results. After acceptance the owning NAP's
failure rules apply. If delivery becomes impossible, terminate the endpoint.
A timeout does not establish whether an effect occurred. The binding MUST NOT
replay it.

On close or termination, stop execution, release input and instance-owned
queues, subscriptions and handles, notify peers under their contracts and
discard late completions for this endpoint. Cleanup MUST work without a guest
callback. Accepted work with an independent lifetime, such as an accepted
intent, survives source termination.

## Web reference binding

On the Web, the runtime MUST run each guest in a dedicated, terminable worker.
The runtime owns the worker code. For `rgba8`, the shell owns a canvas per
instance. It maps one logical unit to one CSS pixel, routes focused input,
exposes actions as accessible buttons and schedules requested frames with
the display clock.
The guest has no access to the DOM or browser APIs. The binding represents
untagged bytes as `ArrayBuffer` and typed arrays by their corresponding views.
Other hosts map these same values and services to their own APIs.

## Interoperability example

These 162 module bytes in hex provide a headless guest. Ignore whitespace.

```text
0061736d0100000001120360027f7f017f60017f017f60037f7f7f000213010a
6e6170706c65745f76310473656e64000003030201020506010181018101072c
03066d656d6f727902000d6e6170706c65745f616c6c6f6300010f6e6170706c
65745f7265636569766500020a1602040041200b0f0020004504404100411610
001a0b0b0b1c010041000b16a26474797065697468656d652e67657462696462
7131
```

With this local template and an independent pin equal to its `x` value,
a runtime offering only `theme` can start the guest.

```json
{
  "kind": 1063, "created_at": 1, "content": "Read the current theme.",
  "tags": [
    ["projection", "napplet-wasm/1"], ["m", "application/wasm"],
    ["x", "864c0a55189a064e48868981d83d3d807105e7c7d53179e468db037aca19586a"],
    ["ox", "864c0a55189a064e48868981d83d3d807105e7c7d53179e468db037aca19586a"],
    ["size", "162"], ["surface", "none"], ["title", "Theme reader"],
    ["R", "theme"], ["O", "identity"]
  ]
}
```

Boot causes one `send` of `a26474797065697468656d652e676574626964627131` in hex.
The decoded [theme](../naps/NAP-THEME.md#wire-protocol) request, one possible
reply and a later push are shown in order. Each map travels separately.

```json
{"type":"theme.get","id":"q1"}
```

```json
{"type":"theme.get.result","id":"q1","theme":{"colors":{"background":"#ffffff","text":"#111111","primary":"#663399"}}}
```

```json
{"type":"theme.changed","theme":{"colors":{"background":"#111111","text":"#ffffff","primary":"#9966cc"}}}
```

The example guest ignores the deliveries. Without `theme`, admission fails
before boot and no request is sent.
