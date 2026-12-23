NAP-FLOW
========

Clocked dataflow
----------------

`draft`

**NAP ID:** NAP-FLOW
**Domain:** `flow`
**Web binding ([NIP-5D](https://github.com/nostr-protocol/nips/pull/2303), informational):** `window.napplet.flow`. Domain presence signals availability.
**Web projection prerequisite:** [Payload values and single-recipient buffer transfer (napplet/naps#166)](https://github.com/napplet/naps/pull/166).

## Description

The shell gives one authorized napplet a bounded sequence of work on a clock.
It asks for a particular interval, optionally supplying input. The napplet
returns a result for that interval. A shell can feed that result into the next
processor, keep several intervals in progress or retire work it no longer
needs. Each flow has one processor. The shell selects it under user policy.
The format defines what a processor does with its input and output.
Processing is local to the shell and the bound napplet. Once the napplet
is available, a flow works offline.

## API Surface

A flow starts at the shell. The napplet receives a `FlowHandle` with the
fields of `Flow` and the operations below. A listener registration is local.
It returns a way to stop that listener without closing the flow.

| Operation | Parameters | Result | Wire |
| --- | --- | --- | --- |
| `onOpened` | listener for a `FlowHandle` | unsubscribe | `flow.opened` |
| `FlowHandle.onPull` | listener for a `Pull` | unsubscribe | `flow.pull` |
| `FlowHandle.reply` | `id` (text), `payload` (`FlowValue`), optional `Transfer` | accepted (boolean) | `flow.pull.result` |
| `FlowHandle.fail` | `id` (text), `error` (text) | accepted (boolean) | `flow.pull.result` |
| `FlowHandle.onCancel` | listener for a `Cancellation` | unsubscribe | `flow.cancel` |
| `FlowHandle.signal` | `payload` (`FlowValue`), optional `Transfer` | accepted (boolean) | `flow.signal` |
| `FlowHandle.onSignal` | listener for a `FlowValue` | unsubscribe | `flow.signal` |
| `FlowHandle.close` | none | accepted (boolean) | `flow.close` |
| `FlowHandle.onClosed` | listener for a `CloseReason` | unsubscribe | `flow.closed` |

### Schemas

All identifiers are nonempty text compared exactly. Integers are at most
9,007,199,254,740,991. A field marked optional may be omitted. Only
`payload` admits `null`. Receivers ignore unrecognized fields. Unknown message types are ignored.

**Flow**

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `flowId` | yes | text | Opaque shell identifier, fresh within the authenticated session. |
| `format` | yes | text | Nonempty, case-sensitive name of a format agreed by the shell and processor. |
| `ticksPerSecond` | yes | integer | Positive number of ticks in one second of the processing timeline. |
| `capacity` | yes | integer | Positive maximum number of outstanding pulls on this flow. |

**Pull**

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | yes | text | Assigned by the shell. Never reused within this flow. |
| `start` | yes | integer | First tick, at least zero. |
| `length` | yes | integer | Positive number of ticks. The exclusive end `start + length` must also fit. |
| `payload` | yes | `FlowValue` | Input for the interval. Use `null` for no input. |

An interval is a position on the format's timeline. It does not specify a
wall-clock deadline. Intervals may repeat or overlap. Requests for the same
interval have distinct identifiers.

**Result**

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `id` | yes | text | From the pull being answered. |
| `payload` | on success | `FlowValue` | Output for that pull, including an explicit `null` when appropriate. |
| `error` | on failure | text | Nonempty description safe for the recipient. |

**Cancellation**

| Field | Required | Type | Notes |
| --- | --- | --- | --- |
| `pullId` | yes | text | The retired pull's `id`. |
| `reason` | yes | `"cancelled"` or `"expired"` | Work withdrawn or consumer deadline reached. |

**CloseReason**

| Value | Meaning |
| --- | --- |
| `"closed"` | Either participant ended the flow normally. |
| `"revoked"` | The grant or authenticated session ended. |
| `"overloaded"` | A queue, message size or other resource limit was exceeded. |
| `"invalid"` | A participant violated the flow contract. |
| `"failed"` | Delivery or processing infrastructure failed. |

### Formats and values

The format specifies the meaning of input, output and control signals.
Its name grants no authority and requires no discovery operation. A processor
that cannot handle the offered format or clock SHOULD close the flow before
processing work. A change to the descriptor requires a fresh flow.

**FlowValue**

A payload is one of the following values. Records and lists may contain any
of these values recursively. An absent field differs from a field set to null.

- Null, a boolean, text or a finite number.
- A dense list or a plain record keyed by text.
- A fixed-length octet buffer or a numeric view of one. A numeric view holds
  signed or unsigned integers or floating-point values.

Every binding MUST support the full set, including binary values. Cycles,
shared mutable storage, nonnumeric views and capabilities are excluded.
Repeated references are allowed. A handoff MUST preserve their identity
within the payload, each view's numeric type, byte offset and length, and
all backing bytes, including floating-point bit patterns. A binding MUST NOT
substitute text, numeric properties or lower precision data for a binary value.
Byte limits count each distinct backing buffer at its full size once per payload.

**Transfer**

For pulls, replies and signals in either direction, a binding MUST let the
sender transfer ownership of selected buffers to the sole recipient. The
sender may supply a local list of buffers to move. The list is never a wire
field. Each entry MUST be a distinct, attached buffer reachable from the
payload, directly or through a view. The binding MUST validate the whole
operation before moving any buffer.

By default the recipient gets a snapshot at send time. For a successful
transfer the sender loses access to the listed buffers at handoff. The
recipient sees the same value either way. Later writes cannot change the
recipient's copy. Local refusal, including lack of capacity, leaves every
buffer with the sender. Cancellation after handoff does not restore ownership.
The Web binding depends on the [proposed Web payload and transfer rules](https://github.com/napplet/naps/pull/166).
The current [NIP-5D wire format](https://github.com/nostr-protocol/nips/pull/2303)
specifies JSON objects. Its wording also needs to allow these payloads before
a binary Web binding can claim conformance.

## Wire Protocol

Messages follow the `domain.action` envelope. Each row lists the fields
besides `type`. A named record in the table contributes its fields directly.

The shell and one processor are the two endpoints. The shell MUST match
each incoming message to the flow on the bound session. It MUST NOT forward
a FLOW envelope to another processor. To use one result as another
processor's input, the shell issues a new pull on that processor's flow.
No destination address appears in the envelope.

| Type | Direction | Payload fields |
| --- | --- | --- |
| `flow.opened` | shell → napplet | `Flow` |
| `flow.pull` | shell → napplet | `flowId`, `Pull` |
| `flow.pull.result` | napplet → shell | `flowId`, `Result` |
| `flow.cancel` | shell → napplet | `flowId`, `Cancellation` |
| `flow.signal` | either direction | `flowId`, required `payload` (`FlowValue`) |
| `flow.close` | napplet → shell | `flowId` |
| `flow.closed` | shell → napplet | `flowId`, `reason` (`CloseReason`) |

Only pulls have request/result correlation. A signal conveys setup or status
for its flow. It neither requests work nor answers a pull. Signals cannot
release capacity. Cancellation and close have no acknowledgement request.

### Examples

The shell requests measurements of consecutive video frames. One finishes before the other.
Arrows point to the recipient, with the shell on the left.

```text
→ {"type":"flow.opened","flowId":"v","format":"example.luminance","ticksPerSecond":25,"capacity":2}
→ {"type":"flow.signal","flowId":"v","payload":{"width":96}}
→ {"type":"flow.pull","flowId":"v","id":"a","start":20,"length":1,"payload":null}
→ {"type":"flow.pull","flowId":"v","id":"b","start":21,"length":1,"payload":null}
← {"type":"flow.pull.result","flowId":"v","id":"b","payload":{"luma":0.42}}
→ {"type":"flow.cancel","flowId":"v","pullId":"a","reason":"expired"}
← {"type":"flow.pull.result","flowId":"v","id":"a","payload":{"luma":0.53}}
```

The last result crossed the cancellation in transit. The shell ignores it.
Before the result for `b`, a third pull would have exceeded capacity. After
the cancellation both places are free. The same flow can request tick 20 again.

```text
→ {"type":"flow.pull","flowId":"v","id":"c","start":20,"length":1,"payload":null}
← {"type":"flow.pull.result","flowId":"v","id":"c","error":"frame unavailable"}
← {"type":"flow.close","flowId":"v"}
→ {"type":"flow.closed","flowId":"v","reason":"closed"}
```

An answer containing both `payload` and `error` for an outstanding pull
instead terminates the flow with `reason` equal to `"invalid"`.

### Error Handling

A binding MUST reject a locally invalid operation before emission. Examples
include a zero length, an excluded value, an invalid transfer list and a
second reply to the same pull. Rejection leaves outstanding work unchanged.
A sender reports local acceptance only. A refusal returns false for a boolean
operation unless the projection raises an error for invalid input. Acceptance
does not confirm receipt or processing. A valid failure result ends only the
matching pull.

The receiver MUST discard unbound sources and
unknown or ended flows. The shell MUST ignore a result with a well-formed
but nonpending `id` before inspecting its output. For a recognized message
on a live flow, a wrong direction, missing required field, invalid field
or result with both or neither outcome terminates the flow as `"invalid"`.
An unknown cancellation is harmless. No error reveals another session.

## Shell Behavior

### Local processing boundary

The shell MUST keep FLOW isolated from its networking and signer services.
Every operation MUST work with both services unavailable once the processor
and its inputs are present. The shell MUST NOT make a network request,
contact a relay, invoke a signer or prompt for signing in response to any
FLOW message. This includes errors, cancellation and close.

The shell MUST treat format names, signals, inputs, results and error text
as data. It MUST NOT forward them to those services or dispatch a nested
request to another domain, even if the session holds a separate grant.
A record that resembles a signing request is just a record. A URL is just
text. Acquiring an artifact or input under separate authority is outside FLOW.

The shell can observe the envelope, interval, byte count, timing and outcome
locally without serializing the payload. FLOW defines no Nostr event or
network encoding.

### Lifecycle

1. **Open.** The shell MUST bind a flow to one live, authorized napplet
   session. It MUST deliver `flow.opened` before any work or signals.
   Refusal leaves no flow and sends no opening. The descriptor stays fixed.
2. **Pull.** Before sending, the shell MUST reserve one place and record
   the pull. At capacity it MUST refuse new work locally without sending or
   displacing another pull. For each accepted result it MUST retire that id
   and free its place before notifying the consumer. Results may arrive in
   any order. The binding MUST permit at most one answer per live pull.
3. **Cancel.** When the consumer withdraws work or its local deadline expires,
   the shell MUST retire the pull, release its place and send `flow.cancel`.
   The first result or cancellation processed by the shell wins. A binding
   receiving cancellation for a pending pull MUST retire it, suppress
   undelivered work and notify listeners for work already delivered. Cancellation does
   not undo processing that already occurred. There is no automatic retry.
4. **Order.** Each direction preserves send order on a flow. The binding
   MUST retain an opening and each kind of delivery until its first listener
   attaches, subject to cancellation, closure and finite limits. Drain
   pending deliveries of that kind in order. Register listeners when
   handling the opening to observe order across kinds.
5. **Limits.** The runtime MUST bound live flows, queued work, control traffic
   and payload sizes. Policy sets limits. A receiver unable to retain or
   deliver valid traffic MUST end the flow as `"overloaded"` for exhaustion
   or `"failed"` for transport failure. It MUST NOT silently drop accepted work.
6. **Close.** On close, revocation, session replacement or failure the shell
   MUST stop delivery, retire all work and release resources. It MUST notify
   the local consumer once and send one `flow.closed` if the processor is
   still reachable. Revocation and session replacement use `"revoked"`.
   A processor calling `close` stops accepting work and sends `flow.close`
   once. A binding forced to end locally MUST notify its listeners with the
   local reason and request closure if possible. Closure discards undelivered
   work and signals. The terminal reason remains available to late close
   listeners. Repeated closes and messages after closure have no effect.

## Security Considerations

The runtime MUST authenticate the endpoint against the verified manifest
and artifact before opening and accept messages only on that live registration.
A domain declaration, format, flow identifier or payload is never a grant.
A replacement document cannot inherit pending work. Two sessions may use
the same pull id without sharing results. The runtime MUST apply user
policy on opening and withdraw access on revocation.

The consumer validates the meaning of every result before using it. The
runtime MUST NOT take routing or authority from processor data. A view can
expose its entire backing buffer. Senders MUST isolate any bytes the recipient
is not authorized to see. A flow conveys no signing, storage or network
access. The [local processing boundary](#local-processing-boundary) applies
even if a processor is malicious or the shell is online.

## Implementations

No released implementation is claimed for this draft.

## Changelog

- `321615c` - Define shell-driven interval requests, bounded outstanding work, cancellation, control signals and session-scoped closure.
- `4d9bccf` - Require offline operation, binary payloads and single-recipient buffer transfer. Make napplet/naps#166 a prerequisite for the Web projection.
- `04af0ec` - Require isolation from networking and signer services even when the session holds other grants. Describe local observability.
- `42d70d6` - Keep each envelope on its bound flow. Clarify chaining and the pending NIP-5D wire format change.
