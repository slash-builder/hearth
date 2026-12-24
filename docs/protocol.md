# Quickring Wire Protocol — v1

**Status:** v0 implemented (2026-06-06, tag `v0`) — the v0 subset (sessions,
pub/sub, presence digest) is live in the hub (`quickring/hub`), Fabric Kit, and
the v0 agent. Checked against the reference hub's source on 2026-10-27, it
also implements pairing, offline catch-up, `DPresence`, publish dedup, rate
limits (with per-session publish limits of 60/sec and 6000/hour rather
than the table's 10/sec and 600/hour, and except the carrier-session
rate, below), and roster read
(`TRoster`). `TUnsubscribe` is defined in the schema
but the reference hub has no handler for it: it answers with
`RError(UNKNOWN_MESSAGE_TYPE)`. E2E: the hub relays payloads as
opaque bytes, and client-side sealing (E0, E1) is implemented in the reference
client SDK (Fabric Kit); per-level status and its limits are in
[`encryption.md`](encryption.md) §1.2 and the README's "Encryption:
implementation status". Per-resource keys (E2) and later levels are
spec-only. Canonical schema: [`../proto/quickring/v1/quickring.proto`](../proto/quickring/v1/quickring.proto).
The reference hub does not yet apply the carrier-session-rate limit
(5/minute per account from new IPs), which predates 2026-11-11 under the
name "Connection rate".
Rules added on 2026-11-11 that the reference implementations do not yet
follow (checked against their source that day):

- **Reference hub (`quickring/hub`):**
  - does not echo the `quickring.v1` subprotocol;
  - resets its idle timer on WebSocket Ping/Pong frames;
  - re-validates a session's registration only when a `TPing` arrives,
    not on its own clock, and treats a re-validation check that errors
    as passed, with no time limit;
  - never re-validates a session whose `THello`-time registration
    lookup failed;
  - does not enforce a negotiated `max_envelope_size` lower than
    1 MiB, fixes any lower `max_envelope_size` a client offers with no
    128 KiB floor, does not bound a `TPublish` envelope at 96 KiB
    (only its payload, at 64 KiB), and caps an `RCatchUp` batch by
    entry count (500) rather than by the negotiated value, so one
    batch can exceed even the 1 MiB hard ceiling;
  - does not limit carrier-session establishment or unauthenticated
    sessions per source address;
  - has no 10-second establishment deadline (only the 90-second idle
    timer);
  - does not close the session on a zero-length binary message;
  - closes on an oversized message without close code 1009 and, in any
    state, can hold a fragmented message plus its next frame, up to
    about 2 MiB, because its WebSocket library checks a message's size
    only after reading the whole frame.
- **Fabric Kit:**
  - does not offer `quickring.v1` and does not fail an upgrade response
    that names a subprotocol it did not offer;
  - sends `TVersion.max_envelope_size` as 0 and does not enforce a
    negotiated ceiling;
  - ignores a text message or a zero-length binary message instead of
    closing the session;
  - does not bound received messages at the 1 MiB ceiling before
    buffering them (its WebSocket library's defaults allow far more).

Rules added on 2026-12-23 that the reference implementations do not yet
follow (read in their source on that date, the reference hub and
Fabric Kit): the hub refuses `account/<id>/mailbox/<name>`
with `TOPIC_INVALID`, ignores `TCatchUp.after_message_id`, never sets
`RCatchUp.cursor_applied` and never sends `RVersion.hello_pop_format`;
Fabric Kit signs only the unlabeled proof-of-possession message (it
already applies the identifier rule before signing, `hello_id_ok`) and
documents `RCatchUp.server_time_ms` as the next cursor even when
`has_more` is true. Neither yet follows the other rules added that day
(the safe watermark, the `TCatchUp` check order, the hub-authority
canonical form, the challenge-length and unknown-format rules, and the
downgrade rules for a device that has proved the labeled format). Each
gap fails closed or falls back as the rules below describe.

Interoperability is unaffected by the subprotocol gaps in the
meantime, because absence of a subprotocol is tolerated in both
directions and `TVersion` does all version work.
**Audience:** Quickring hub developers, SDK developers, third-party
integrators.
**Scope:** The full Quickring wire standard — both the **base layer** (the
envelope, tags, the T/R/D grammar, errors, addressing) and the **fabric layer**
(sessions, networked pub/sub, pairing, presence, offline catch-up, E2E) — spoken
between Quickring agents and the Quickring hub over a conforming carrier
(in v1, WebSocket over TLS; see "Carriers"). The canonical
schema is [`../proto/quickring/v1/quickring.proto`](../proto/quickring/v1/quickring.proto);
this document is normative for semantics. See "Protocol layering" for who
*implements* each layer.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all
capitals, as shown here.

---

## Protocol layering

Quickring's standard is two layers, **both owned by Quickring** and both defined
here (ADR-0002). The split is who *implements* each layer, not who owns it.

| Layer | Covers | Implemented by |
|-------|--------|----------------|
| Base layer | the envelope (`tag` + `oneof`), tag correlation, the T/R/D grammar, the `RError` mechanism, the addressing model | DeviceNix **message-kit** on-device (and any client's transport core) |
| Fabric layer | session lifecycle, networked pub/sub wire, pairing, presence, offline catch-up, E2E encryption, the feed convention | the Quickring daemon / hub |

The canonical Envelope is defined in this standard's `.proto`
([`../proto/quickring/v1/quickring.proto`](../proto/quickring/v1/quickring.proto)) —
**not** imported from elsewhere. DeviceNix message-kit is a *conforming
implementation* that adopts the Quickring envelope as its canonical on-device bus
format: a message is one Quickring envelope end to end, and crossing the box
boundary only swaps the *transport* (`AF_UNIX` socket ↔ the hub carrier,
WebSocket in v1). The Quickring
daemon registers with the message-kit router as the **remote-transport provider**.

> **Note (ADR-0002, 2026-06-05):** earlier drafts said the envelope was owned by
> the messagekit base protocol and merely *imported* by Quickring. That is now
> reversed — the envelope is part of the Quickring standard, defined here, and
> message-kit implements it. The "The envelope" and "Tag discipline" sections
> below are therefore **canonical**, not historical. QR-14 tracks any further doc
> reorganization; QR-13 the DeviceNix ↔ Quickring integration.

---

## Design ethos

Quickring's wire protocol is heavily influenced by **Plan 9's 9P
protocol** — not in encoding (we use protobuf, not 9P's hand-rolled
binary format), but in *discipline*:

- A small, fixed set of message types. v1 has **24** envelope
  variants (9 T/R pairs, plus `RError` and five D-pushes); aim to
  stay under 30 for the life of the protocol. The discipline is the
  point, not a hard number — every new type should earn its place.
  Six slots of headroom is not much: the next additions should be
  new *steps* of existing interactions (a server-issued handle plus
  a step enum, the 9P `Twalk` pattern) or application-layer
  payloads, not new variants.
- Every client request is paired with exactly one server response,
  correlated by a per-message **tag**, for as long as its session
  lasts.
- Server-pushed messages (deliveries, presence updates) are a
  separate, visibly-distinct category.
- Multi-step interactions use server-issued session handles instead
  of inventing new message types per step.
- Errors are first-class: any request can be answered with an error
  response carrying the same tag.
- The protocol is versioned from message one. Version negotiation
  happens before any other traffic.

The goal: a developer reading a packet capture should be able to tell
instantly which direction a message flows, whether it expects a
reply, and what interaction it's part of.

---

## Transport

Quickring is two services, not one. Don't conflate them:

- **`api.quickring.me`** — a conventional HTTP API (signup, account
  recovery, initial auth-token exchange, device registration).
  Request/response, no long-lived connections. **Rust + axum** per the
  Lockamy Studios language convention locked 2026-05-30 (pivoted from
  Go + Gin); consumes Service Kit (LS-41) for scaffolding. This
  document does **not** cover the HTTP API.
- **`ws.quickring.me`** — the hub: the long-lived service this
  document specifies, reached over the carrier in "Carriers". Implemented in Rust on top of `axum`'s
  WebSocket support (`axum::extract::ws`), which sits on `tokio` +
  `hyper` + `tokio-tungstenite`. The one-reader / one-writer concurrency
  model the hub needs maps directly onto tokio's async task pattern
  (a read task + a write task per connection sharing the WebSocket
  via `SplitSink` / `SplitStream`).

- **Carrier:** how envelopes travel between a client and the hub is
  specified once, in "Carriers" below. The channel, endpoint,
  subprotocol and framing for v1 are in its "WSS binding" subsection.
  Apart from the WSS binding, this document does not depend on which
  carrier is in use.
- **Max envelope size:** 1 MiB, on every carrier. Larger payloads
  (file transfer) are handled out-of-band via WebRTC or Bitchain in
  v1.5+ and never traverse the hub.
- **Timestamps:** All timestamps on the wire are unix milliseconds,
  UTC. No exceptions, no local time, no timezone offsets. In Go this
  is `time.Now().UTC().UnixMilli()`; in Dart, `DateTime.now()
  .toUtc().millisecondsSinceEpoch`. Display-local conversion happens
  only at the UI edge, never on the wire.

---

## Carriers

A **carrier** is the transport that moves envelopes between one client
and one hub. A **session** (see "Session lifecycle") runs over exactly
one **carrier session**: the span from the carrier being established
to its loss or close. Everything this document says about sessions
(tag tracking, version negotiation, authentication, heartbeats,
subscriptions, rate limits) is scoped to the session, never to a
carrier artifact such as a TCP connection, an HTTP request or a
stream.

The envelope, the T/R/D grammar, the order in which the hub accepts
and delivers messages, authentication and proof-of-possession, and
end-to-end encryption are **carrier-independent**. A carrier is a
property of the client's link to the hub. On a device it sits beneath
the remote-transport provider (see "Protocol layering") and is
invisible to the local router and to message-kit.

v1 defines one carrier, the **WSS binding** below. It is the only
conforming v1 carrier for every hub: public, self-hosted or local. A
new carrier becomes conforming only through a revision of this
standard that specifies it in full against rules 1–7 of the carrier
contract below. A carrier defined by an implementation is not
conforming.

### The carrier contract (normative)

Any conforming carrier MUST:

1. **Present each session with a reliable, ordered, bidirectional,
   message-preserving stream of envelopes.** Retransmission inside
   the carrier to achieve this is allowed and invisible to the
   session. A carrier that can lose, duplicate or reorder envelopes in
   either direction does not conform. Reliability holds only for the
   life of the carrier session: envelopes in flight when it ends may
   be lost (rule 4). Recovery is a session-level matter: `TCatchUp`
   recovers deliveries, and a retried `TPublish` with the same
   `client_message_id` recovers a publish.
2. **Carry envelope bytes verbatim and opaquely.** A carrier MUST NOT
   lift any envelope field (topic, tag, message or device ids, payload
   type) or any credential carried in an envelope, including
   `THello.bearer_token`, `THello.device_key_signature` and
   `THello.resume_token`, into
   carrier metadata: URLs, query strings, headers, event names. This
   keeps what an intermediary can observe the same on every carrier
   (TLS may terminate at an intermediary such as a CDN, so URLs and
   headers are visible there and may be logged). It also guarantees
   that a topic is never URL-decoded or path-normalized, which would
   break the E2E associated data (`encryption.md` §6.3).
3. **Enforce the envelope ceiling before buffering.** The receiver
   checks the hard ceiling (1 MiB) against the length
   of the **envelope bytes** before allocating or reading them, and it
   does so before authentication as well as after. Carrier encoding
   overhead (length prefixes, base64) does not count toward the
   envelope ceiling. It does count toward the carrier's own buffer
   limits.
   - An envelope over the hard ceiling MUST cause the receiver to
     close the carrier session without decoding it and without
     sending an `RError`.
   - Once `RVersion` has fixed a lower `max_envelope_size` (see
     "Version negotiation"), a receiver SHOULD enforce that value too,
     and a receiver that does MUST NOT act on an envelope over it.
     Such an envelope is within the hard ceiling, so a hub MAY read
     it. If the hub reads it and it is a T-message, the hub MAY answer
     `RError(code=ENVELOPE_TOO_LARGE)` on that tag without performing
     the request; in every other case the receiver MUST close the
     carrier session. For a receiver that enforces the negotiated
     value, these are the only conforming outcomes.
   - A carrier MUST hold its per-session buffering to a fixed bound.
     Until `THello` has completed, it MUST NOT buffer more than one
     envelope ceiling (1 MiB) of unprocessed input for the session. A
     receiver MAY enforce a ceiling lower than 1 MiB before
     authentication.
4. **Treat carrier loss as session loss.** When the carrier session
   ends, the session ends with it. A carrier MUST NOT replay envelopes
   across sessions or resume a session at the carrier layer. Recovery
   is the existing path only: a new session (optionally presenting
   `THello.resume_token`) followed by the canonical reconnect recipe
   (`TSubscribe` then `TCatchUp`, see "Subscribe"). A carrier-level
   resume (for example, from a last-received event id) would be a
   second catch-up path, which this protocol forbids.
5. **Leave version authority with `TVersion`.** A carrier's endpoint
   path and any subprotocol or media-type identifier name the
   **binding**. They never negotiate the protocol version. The in-band
   `TVersion`/`RVersion` exchange is the only version authority on
   every carrier.
6. **Be selected by configuration or discovery, never by negotiation
   inside the protocol.** No envelope variant, field or capability
   flag announces, requests or switches a carrier. Discovery results
   are unauthenticated hints: they may choose among carriers and
   endpoints the client is already configured to accept, but they
   never add one and never relax TLS or authentication.
7. **Bind every envelope to the peer that authenticated the
   session.** Identity and authority come only from in-band envelopes:
   `TVersion`/`THello`, including device proof-of-possession
   (`THello.device_key_signature`), or, for a device being paired, its
   `TPair(CLAIM)`, which authorizes nothing beyond waiting for that
   pair session's `DPairResult` and never makes the session Ready. A
   carrier MUST NOT authenticate a session, resolve an account or
   device, or accept any credential in place of `THello`. From the
   first envelope of a session, the carrier MUST guarantee that every
   envelope delivered into the session came from the same peer, and
   that the session's responses and pushes reach only that peer, at
   least as strongly as the continuity of one WebSocket connection
   guarantees it on the WSS binding. The peer that completes `THello`
   (or, on a pairing session, `TPair(CLAIM)`) is therefore the peer
   that sent `TVersion`. A carrier whose session spans more than one
   transport connection or request needs a **carrier session
   credential**. That credential is high-entropy; issued by the hub
   when the carrier session is established, before any envelope is
   accepted on it; carried only in a request header, never in a URL or
   query string; valid for exactly one session and void when that
   session ends; and never logged. A request with a missing, unknown,
   expired or mismatched credential is rejected without affecting any
   session.

### Stream framing

A carrier whose underlying transport is a byte stream (one with no
message boundaries of its own) MUST frame envelopes as follows, and
every such carrier uses this same framing:

```
frame = len32 ‖ envelope_bytes
```

`len32` is a big-endian `uint32` giving the byte length of
`envelope_bytes`, which is one protobuf-encoded `Envelope`. This
matches the big-endian `len16` / `be64` convention used elsewhere in
this standard.

- The receiver MUST apply rule 3 to `len32` **before** reading the
  body. A `len32` greater than 1 MiB MUST cause the receiver to close
  the carrier session without reading the body. A `len32` within
  1 MiB but greater than a lower `max_envelope_size` fixed by
  `RVersion` is handled as rule 3 says.
- A `len32` of 0 is malformed (the condition the `MALFORMED_ENVELOPE`
  error code names, here without an `RError`). The frame carries no
  envelope and therefore no tag to answer on, so the receiver MUST
  close the carrier session without answering it, even though an
  empty byte string would decode as an `Envelope` with no fields set.
- A frame MUST contain exactly one envelope. Frames MUST NOT be split
  or merged: one frame, one envelope.

The WSS binding does not use stream framing, because WebSocket
messages already preserve boundaries. The framing exists so that any
stream carrier this standard adds later (an HTTP streaming body, a
WebTransport stream) has one definition to follow.

### WSS binding

The canonical v1 carrier: WebSocket (RFC 6455) over TLS.

- **Channel:** WebSocket over TLS. TLS is terminated at the hub's
  edge: the CDN in front of the public hub, or the hub or its reverse
  proxy when self-hosted.
- **Endpoint:** `wss://ws.quickring.me/v1`. The path names the major
  version of the binding. Self-hosted hubs serve the same path on
  their own host.
- **Credentials:** credentials carried in envelopes, and envelope
  fields of any kind, MUST NOT appear in the URL, the query string,
  `Sec-WebSocket-Protocol` or any other upgrade header (rule 2).
  `Sec-WebSocket-Protocol` carries only binding identifiers. The only
  hub credential permitted in a request header is a carrier session
  credential under rule 7, and the WSS binding has none, because one
  WebSocket connection is one carrier session.
  Authentication happens in-band, in `THello` (rule 7).
- **Carrier session:** one WebSocket connection. Over RFC 8441 or
  RFC 9220 that WebSocket is carried on one HTTP stream. The session
  is scoped to the WebSocket connection, not to the underlying TCP or
  QUIC connection. Where several WebSocket connections share one
  underlying connection, their sessions MUST NOT share any state.
- **Framing:** one protobuf-encoded `Envelope` per WebSocket
  **binary** message. No envelope spans two messages, and no message
  carries two envelopes. A text message is a protocol violation. A
  receiver MUST close the session on receiving one, in any session
  state, without answering it; the close code is not specified. A
  zero-length binary message is malformed in the same way as a
  `len32` of 0 (see "Stream framing"): it carries no envelope, so the
  receiver MUST close the session without answering it.
- **Envelope ceiling:** from the moment the upgrade completes, before
  any `THello`, a receiver MUST bound every WebSocket frame and every
  reassembled message at 1 MiB before buffering it. The bound on a
  frame includes the payload already buffered for the fragmented
  message it continues: a frame whose declared length, added to that
  payload, exceeds 1 MiB MUST be refused before its payload is read.
  The receiver MUST close the session when a bound is exceeded
  (rule 3) and SHOULD close with close code 1009 (Message Too Big).
  Bounding only the reassembled message is not enough, because one
  oversized frame is buffered before reassembly starts.
- **Liveness:** liveness is in-band (`TPing`/`RPing`, see
  "Heartbeats"). WebSocket Ping/Pong control frames carry no protocol
  meaning. Either end answers them as RFC 6455 requires, but they do
  not reset the hub's idle timer, neither presence nor revocation
  depends on them, and a client MUST NOT use them in place of
  `TPing`.
- **Subprotocol:** `quickring.v1`, the binding identifier for this
  major version. It identifies the binding. It does not negotiate
  the protocol version (rule 5).
  - A client MUST offer `quickring.v1` in `Sec-WebSocket-Protocol`
    on the upgrade request, except as the platform carve-out below
    allows.
  - Matching is exact and case-sensitive. When the offer includes
    `quickring.v1`, alone or among other values, a hub that serves
    `/v1` MUST echo `quickring.v1` and nothing else.
  - When the offer does not include `quickring.v1` (there is no
    offer, or it names only values the hub does not know), the hub
    MUST complete the upgrade with no `Sec-WebSocket-Protocol`
    header, exactly as for no offer. It MUST NOT refuse the upgrade.
  - A hub MUST NOT echo a value the client did not offer.
  - Absence of a subprotocol is tolerated on `/v1` for the life of
    the v1 binding, because some clients offer no subprotocol. The
    client's MUST-offer is therefore not enforceable by the hub.
  - A client that offered `quickring.v1` and receives an upgrade
    response with no `Sec-WebSocket-Protocol` header MUST continue as
    if the hub had echoed it, because the hub may not implement
    subprotocol selection. It MUST NOT fail the connection and MUST
    NOT retry without the offer.
  - A client MUST fail the connection if the response names a
    subprotocol it did not offer (RFC 6455 §4.1). Where the client's
    WebSocket library does not perform this check, the client does.
  - **Platform carve-out:** a client on a platform whose WebSocket
    API fails the connection when the server selects none of the
    offered subprotocols (web browsers do) MAY omit the offer.
  - Neither side branches protocol behaviour on the subprotocol.
    `TVersion` remains authoritative. A hub that echoes
    `quickring.v1` still answers an unsupported `TVersion` with
    `RError(VERSION_INCOMPATIBLE)`.
- **Same carrier, no spec change:** WebSocket over HTTP/2 (RFC 8441)
  or HTTP/3 (RFC 9220), and WSS tunnelled through an explicit HTTP
  `CONNECT` proxy, are this same binding. They are usable wherever
  the edge and the client support them. A client MUST NOT relax TLS
  certificate validation to traverse a proxy, and proxy credentials
  are never hub credentials.

---

## Message categories

Every message belongs to exactly one of three categories, indicated
by the prefix of its type name:

| Prefix | Direction | Semantics |
|---|---|---|
| **T** | Client → Server | A client request. Carries a tag. For as long as its session lasts, it receives exactly one terminal response (its R-message or an RError) with the same tag; see "Tag discipline". |
| **R** | Server → Client | A server response to a previously-received T-message. Carries the same tag as the request. |
| **D** | Server → Client | A server-pushed message, unsolicited. Carries `tag = 0`. The client does not respond. |

This three-way split is the core discipline. When designing a new
interaction, the first question is: "Is this T/R (request/response)
or D (push)?" There is no fourth category.

---

## The envelope

Every message on the wire is a single `Envelope`:

```protobuf
syntax = "proto3";
package quickring.v1;

message Envelope {
  // Correlation tag. Echoed by the server in the matching R-message
  // or RError. Set to 0 for D-messages. Every T-message in v1
  // expects a response and therefore carries a non-zero tag; there
  // are no fire-and-forget T-messages in v1 (TPing included — it
  // always gets an RPing).
  uint32 tag = 1;

  // Exactly one of these is set per envelope.
  oneof body {
    // Session lifecycle
    TVersion     t_version     = 10;
    RVersion     r_version     = 11;
    THello       t_hello       = 12;
    RHello       r_hello       = 13;
    TPing        t_ping        = 14;
    RPing        r_ping        = 15;

    // Topic operations
    TSubscribe   t_subscribe   = 20;
    RSubscribe   r_subscribe   = 21;
    TUnsubscribe t_unsubscribe = 22;
    RUnsubscribe r_unsubscribe = 23;
    TPublish     t_publish     = 24;
    RPublish     r_publish     = 25;

    // Offline catch-up
    TCatchUp     t_catchup     = 30;
    RCatchUp     r_catchup     = 31;

    // Device pairing
    TPair        t_pair        = 40;
    RPair        r_pair        = 41;

    // Roster read
    TRoster      t_roster      = 50;
    RRoster      r_roster      = 51;

    // Error response (replaces any R-message)
    RError       r_error       = 99;

    // Server-pushed deliveries (D-messages)
    DDeliver        d_deliver          = 100;
    DPresence       d_presence         = 101;
    DPairClaim      d_pair_claim       = 102;
    DPairResult     d_pair_result      = 104;
    DSessionRevoked d_session_revoked  = 105;
  }

  reserved 52 to 59, 106;
}
```

Every message type defined anywhere in this document appears in this
`oneof`. There are no "implied" or "to-be-added" variants; if a
message isn't here, it isn't part of v1.

(Field number 103 is intentionally skipped to leave 102–103 grouped
as the pairing D-pushes' immediate neighbourhood while keeping the
slot open for a future `DPair*` push without renumbering.)

Two reservations are enforced by the schema rather than left to a
comment, so `protoc` rejects anything that tries to claim them:

- **52–59** are held for the roster family (see "Roster read").
- **106** is held for a future `DRosterChanged` push, which is
  deliberately **not** defined in v1 — see "What's deliberately not
  in v1". Un-reserving a number is then a deliberate act, which is
  the point.

The `oneof` makes the message type explicit and allows the protocol
to add new types in future versions without breaking older clients
(they ignore unknown variants).

---

## Tag discipline

- Tags are 32-bit unsigned integers, allocated by the client.
- A client must not reuse a tag while a response is still
  outstanding for it.
- Tag `0` is reserved for D-messages (server pushes). Every
  T-message in v1 carries a non-zero tag and expects a response.
- Clients may allocate tags sequentially or randomly; the server
  does not interpret tag values, only echoes them.
- The server tracks outstanding tags per session. If a client
  sends a T-message with a tag that is already in flight, the server
  responds with `RError(tag=duplicate_tag, code=TAG_IN_USE)`. Tags
  have no meaning across sessions: when a session ends, every
  outstanding tag on it is abandoned unanswered, and a new session
  starts with no tags in flight.

**One T, one R.** For as long as its session lasts, every T-message
receives exactly one terminal response (its R-message or an
`RError`) with the same tag, after which the tag is free for reuse.
If the session ends first, the T-message receives no response. A
T-message
**never** produces two responses on the same tag. Where an
interaction needs to signal something later (e.g. device-pairing
approval, which waits on a human), that later signal is a
D-message on `tag = 0`, not a second R. This rule is what lets the
SDK model every request as a single promise that resolves or
rejects exactly once.

The client correlates an `RError` to its originating request purely
by tag. `RError` deliberately does **not** carry a field naming
which request type it answers — the SDK already holds the
tag → request-type mapping, and duplicating it on the wire would be
redundant and another thing to keep consistent.

The SDK shields developers from tag allocation entirely; tags are an
implementation detail of the protocol layer.

---

## Session lifecycle

A Quickring session is the lifetime of one **carrier session** (see
"Carriers"). On the WSS binding, that is one WebSocket connection.
The session begins when the carrier session is established and ends
when the carrier session is lost or closed, by either side, for any
reason. A session never outlives its carrier session and never moves
to another one. Continuity across sessions is provided only by
`resume_token` and `TCatchUp`. Every session traverses these states
in order:

```
   (carrier up) ──> Version ──> Hello ──> Ready ──> (carrier closed)
```

Where the server is said to close the session, it ends the session by
closing its carrier session. Where comments in the schema say
"connection", they mean the session.

**Establishment deadline.** This governs the states before Ready.
Within 10 seconds of a carrier session being established (on the WSS
binding, from the moment the upgrade completes), the hub MUST either
have sent `RHello` on it or have placed it in pairing wait (a new
device that has received `RPairClaimed`; see "Device pairing").
Otherwise the hub MUST close it, regardless of any traffic on it.
Pairing wait has its own timeout, the pair session's expiry. The hub
SHOULD close the carrier session once it has delivered `DPairResult`.

### 1. Version negotiation

The **first message** in every session, in both directions, is a
version negotiation. No other traffic is permitted until version is
agreed.

```protobuf
message TVersion {
  // Highest protocol version the client supports.
  // For v1 this is exactly "quickring.v1".
  string version = 1;

  // Maximum envelope size the client is willing to receive, in bytes.
  // Informational; servers may use this to chunk large RCatchUp
  // responses. The hard ceiling is 1 MiB regardless of this value.
  uint32 max_envelope_size = 2;
}

message RVersion {
  // Highest version both client and server support. May be lower
  // than the client's offered version if the server supports an
  // older protocol.
  string version = 1;

  // Server's max envelope size (the actual ceiling for this
  // session: min of client offer and server limit).
  uint32 max_envelope_size = 2;

  // Server-issued random 32-byte nonce for device proof-of-possession
  // at THello. A paired client signs the proof-of-possession message
  // (see "Proof-of-possession message" below) with its device key and
  // returns the signature in THello.device_key_signature. Empty from
  // servers that do not challenge, which is allowed only before public
  // beta (see "Transition"); a client that holds no registered device
  // key ignores it. Adds no round trip — RVersion already precedes THello.
  bytes hello_challenge = 3;

  // Hub build/version string. Diagnostic only — informational, and it
  // MUST NOT drive any protocol behavior (see below). Empty from a hub
  // that does not set it.
  string server_version = 4;

  // The proof-of-possession message format this hub selects. 0 (or
  // absent): the unlabeled format. 1: the labeled format
  // "qr-hello-pop-v1". Any other value: a client that does not implement
  // it MUST NOT sign and fails the hello. A negotiated field: unlike
  // server_version, a client MUST branch on it.
  uint32 hello_pop_format = 5;
}
```

**Proof-of-possession message.** A client that holds a registered device key and
receives a non-empty `hello_challenge` signs the message that
`RVersion.hello_pop_format` selects, subject to the client rules under
"Transition". Test vectors for both formats are
in "Appendix: conformance vectors".

**Challenge length.** A non-empty `hello_challenge` is exactly 32 bytes.
A hub MUST NOT send any other length. A client MUST refuse to sign a
challenge of any other length and fails the hello. The labeled layout
below relies on this: the challenge has no length prefix, so the
`len16(hub_authority)` that follows it is found only because the
challenge length is fixed.

**Identifier rule (both formats).** `account_id` and `device_id` each
consist entirely of 1 to 128 bytes, each byte in `[A-Za-z0-9-]`. A
client MUST NOT sign either format when an id breaks this rule. A hub
MUST check both ids against it before it verifies any signature, and
MUST refuse with `AUTH_INVALID` when either breaks it.

**Format values.**

- `1`: the **labeled** format. The client MUST sign

  ```text
  "qr-hello-pop-v1" ‖ 0x00
    ‖ hello_challenge                    32 bytes
    ‖ len16(hub_authority) ‖ hub_authority   ASCII
    ‖ len16(account_id)    ‖ account_id      ASCII
    ‖ len16(device_id)     ‖ device_id       ASCII
  ```

  `len16` is the byte length as a big-endian unsigned 16-bit integer.
  The context string is fixed bytes. It does not follow any rename of
  the protocol.
- `0` or absent: the **unlabeled** format,
  `hello_challenge ‖ account_id ‖ device_id`, with no prefixes. It is
  deprecated. It is not injective across `(account_id, device_id)`
  splits, carries no domain-separation context and names no hub. Its
  separation from every other signed material (other device-key
  signatures, and a TLS 1.3 CertificateVerify input when the device key
  is also a TLS key, which begins with 64 bytes of 0x20) rests **only**
  on the identifier rule above: a hub chooses the first 32 bytes, and
  only the rule keeps the bytes that follow them out of that run.
- Any other value: a client that does not implement it MUST NOT sign
  and MUST fail the hello (fail closed). A v1 hub sends only 0 or 1. A
  later format needs the client to offer it first (an additive
  `TVersion` field), so that a hub never selects a format the client
  does not know.

**Hub authority.** `hub_authority` is the name the client verified the
hub under, in canonical form:

- A DNS name is in A-label form (each non-ASCII label as IDNA punycode),
  exactly the name the client sent as the TLS server name (SNI) and
  checked the certificate against, in lowercase ASCII, with no port and
  no trailing dot.
- When the client connected to an IP address, no SNI is sent. The
  authority is then the address in canonical text form (IPv4 dotted
  decimal; IPv6 as RFC 5952 text, without brackets and without a zone
  ID). A hub accepts an IP-literal authority only if it is configured
  with that literal.
- On a carrier with no TLS server identity, it is the hub name the
  client was configured with, in the same form.
- The empty string is invalid, and so is a value longer than 253 bytes.
  A client MUST NOT sign with either, and a hub MUST refuse either. The
  cap keeps the high byte of `len16(hub_authority)` at 0x00.

A hub normalises each name it is configured to serve in the same way,
verifies against each, and refuses with `AUTH_INVALID` when none
verifies. An alias or a CDN name works only if the hub is configured to
serve that name; a client that reached the hub under any other name
fails closed. This binds a proof to one hub, so a hub cannot pass
another hub's challenge through to a client and reuse the proof. It
needs no call to any other service.

**Downgrade protection.** Once a device has proved the labeled format
to a hub, that hub MUST, for as long as it holds that device's
registration, refuse with `AUTH_INVALID` a hello for that device that:

- omits `THello.device_key_signature`;
- carries a signature over the unlabeled format; or
- carries a signature that does not verify under the device's
  registered key.

This holds whatever the hub's transition setting. How the hub remembers
it is implementation.

**Devices with no registered key.** A hello for a device id that has no
registered key keeps bearer-only behaviour: the hub does not reject it,
and it ignores a signature it has no key to verify. A key is registered
only when a device pairs or is provisioned, so such a device has nothing
to prove with. Refusing it would make proof-of-possession a condition
of connecting, which this version does not make. As a consequence,
proof-of-possession proves only registered device ids. A hub or client
that authorizes by `sender_device_id` MUST treat a device id with no
registered key as unproven.

**Revoked device ids.** A device id whose registration was revoked or removed
MUST NOT take the "no registered key" path. The hub refuses every hello for it
with `AUTH_INVALID`, permanently. A removed device that pairs again gets a
**new** device id: pairing mints `new_device_id` at CLAIM (see "Device
pairing"), so the revoked mark stays on the old id and is never cleared. No
registration path (a pairing, including a v1 pairing that carries no
`new_device_id`; provisioning, including device 0 at signup; or recovery)
MUST register a revoked id. Without this rule, removing a registration on revocation would
drop the id into bearer-only behaviour, and any holder of an account
credential could then connect as the revoked device. How the hub remembers a
revoked id is implementation.

**Transition.** A hub that selects format 1 verifies the labeled
message first. It verifies the unlabeled message second only until a
hard end that its operator configures, and every hub release from public
beta on MUST ship with that hard end in effect by default, so that it
verifies only the labeled format. A hub logs the transitions: the first
labeled verification for a device, and each unlabeled acceptance. It
rejects with `AUTH_INVALID` when no permitted format verifies.

**From public beta on, a hub MUST select format 1** (or a later format
the client has offered) **and MUST send a 32-byte `hello_challenge` on
every connection.** It cannot know before `THello` whether the client
holds a registered key, so it challenges every client. A client without
a registered key ignores the challenge. A hub that predates public beta
may send format 0 or no challenge; a client release from public beta on
then fails the hello (below). That is intended. Such a client release
MUST say in its release notes that it cannot connect to a hub that does
not challenge or selects format 0.

On the client side ("public beta" is defined under "Versioning"; a
"registered device key" is a key the hub registered for the device at
pairing or provisioning, as recorded by the client when that pairing or
provisioning completed, not merely a key the device has generated or one
from a pairing that did not complete):

- A client MUST sign the labeled format when the hub selects format 1.
- **Before public beta**, a client that holds a registered device key
  signs the
  format the hub selects. A client that has received format 1 from a
  hub authority SHOULD refuse to sign the unlabeled format for that
  authority again.
- **A client release from public beta on** that holds a registered
  device key MUST
  fail the hello when `RVersion` selects format 0, omits
  `hello_pop_format`, or carries an empty `hello_challenge`. It MUST NOT
  sign the unlabeled format, and MUST NOT fall back to a bearer-only
  hello without a signature. A malicious hub simply never selects
  format 1, so the rule binds the client release, not anything the
  client can observe on the wire.

The hub's refusals for a device that has proved the labeled format
("Downgrade protection") apply at every stage.

A `TVersion.max_envelope_size` of 0 means the client states no
preference. Otherwise the server takes the smaller of the client's value
and its own limit, and raises the result to 128 KiB if it is lower: a
server MUST NOT fix an `RVersion.max_envelope_size` below 128 KiB, and
its own limit is therefore at least 128 KiB. The value `RVersion`
carries is the negotiated `max_envelope_size`; both peers use that value,
not one computed from their own offer, so a client that offered less
than 128 KiB is held to 128 KiB. The negotiated value applies to
envelopes in both directions, and a sender MUST NOT send an envelope
larger than it. The `TPublish` bound under "Rate limits and abuse" keeps
every `DDeliver`, and every `RCatchUp` carrying one delivery, within
128 KiB, and a server splits a catch-up across `RCatchUp` batches
(`has_more`), each holding at least one delivery, to stay within the
negotiated value. This supersedes "Informational" in the `TVersion`
comment and "min of client offer and server limit" in the `RVersion`
comment for the purposes of rule 3 of the carrier contract.

If the server cannot agree on a version (the client offered a
version the server does not implement), the server responds with
`RError(code=VERSION_INCOMPATIBLE)` and closes the session.

Version strings follow the form `quickring.v<major>`. Within a
major version, the protocol is backward-compatible: a v1.3 server
accepts v1.0 clients. Breaking changes bump the major version. The
hub supports `N` and `N+1` simultaneously for a minimum of 90 days
during a major version transition.

`RVersion.server_version` is a **diagnostic-only** field: the hub's
own build/version string, exposed so a client can surface which hub
build it is talking to (e.g. a Version/Diagnostics screen). It is the
server-side counterpart to the client's `ClientInfo` in `THello` —
metadata for humans, never for machines. It carries three hard rules:

- **It MUST NOT drive protocol behavior.** Interoperability and
  negotiation are governed **only** by `version` (field 1). A client
  MAY display `server_version` but MUST NOT branch on it, gate a
  feature on it, or parse it for any behavioral decision. If a client
  needs to condition behavior on server capability, that is a
  `version` bump or a negotiated field — never this string.
- **It is unauthenticated.** `server_version` is not covered by any
  signed or authenticated data (unlike `hello_challenge`), so a
  client MUST NOT make any trust or security decision from it.
- **It is empty-tolerant.** A hub that predates this field, or that
  chooses not to advertise a build, sends it empty; a client renders
  an empty value as "unknown" and MUST NOT treat it as malformed.

The value is an opaque display string. The RECOMMENDED form is
`"<semver>+<shortsha>"` (e.g. `CARGO_PKG_VERSION` plus an optional
`GIT_SHA`), and it SHOULD stay short (≤ 64 bytes); clients MUST NOT
depend on any particular format.

### 2. Hello (authentication)

Once version is agreed, the client authenticates and identifies its
device.

```protobuf
message THello {
  // Account-authentication credential. Modeled as a oneof from day
  // one so that adding client-certificate auth in a later version is
  // an additive change, not a breaking one. v1 implements ONLY the
  // bearer_token arm; the others are reserved and rejected with
  // RError(code=AUTH_INVALID) if sent.
  oneof auth {
    // Bearer token issued by the HTTP auth flow at api.quickring.me.
    string bearer_token = 1;
    // Reserved for v2+. Not implemented in v1.
    // bytes client_cert = 5;
  }

  // The device's stable identifier (UUID). Issued at first device
  // registration; persisted in local storage on the agent.
  string device_id = 2;

  // Optional resume token from a previous session on this device.
  // Presenting a valid resume_token lets the server re-establish
  // the previous session's subscriptions without a fresh round of
  // TSubscribe calls. It does NOT itself replay missed messages —
  // to recover messages sent while offline, the client issues
  // TCatchUp per subscription after RHello. If absent or invalid,
  // the client re-subscribes from scratch.
  optional bytes resume_token = 3;

  // Client metadata for diagnostics. Not used for any auth decision.
  ClientInfo client_info = 4;

  // Device proof-of-possession binding. NOT a oneof arm — it is
  // orthogonal to `auth` and coexists with bearer_token (field 6 is
  // the number the oneof historically reserved for device-key auth).
  // When present, an Ed25519 signature over the proof-of-possession
  // message (the format RVersion.hello_pop_format selects, see
  // "Proof-of-possession message") using the device's
  // registered key. The `auth` credential still resolves the account;
  // if this signature is present the server ADDITIONALLY verifies it
  // against the registered key for (account, device_id) and rejects
  // with RError(code=AUTH_INVALID) on mismatch — binding a
  // self-asserted device_id to a key the holder can prove, without
  // replacing token auth. No key on file for the device → unchanged
  // bearer-only behavior (a device that has never paired is not
  // rejected). Absent → bearer-only too, EXCEPT for a device that has
  // proved the labeled format: see "Downgrade protection". A standalone
  // field precisely so it can bind alongside a token now and later stand
  // alone (tokenless
  // proof-of-possession: auth unset + signature present, once the
  // server can resolve an account from the key) without a wire break.
  bytes device_key_signature = 6;
}

message ClientInfo {
  string platform   = 1;  // "macos", "ios", "android", "web", "linux-headless", "thunderhead"
  string sdk_name   = 2;  // "quickring-dart", "quickring-go", "quickring-js", or third-party identifier
  string sdk_version = 3; // semver
  string app_name   = 4;  // optional; for third-party integrations
}

message RHello {
  // Session identifier. Useful for log correlation; not security-sensitive.
  string session_id = 1;

  // Account this device belongs to.
  string account_id = 2;

  // Resume token to present in the next THello to resume from this
  // point. Rotated each session.
  bytes resume_token = 3;

  // Snapshot of other devices on this account and their current
  // presence. Lets the client populate its UI immediately without
  // needing to wait for DPresence pushes.
  repeated DevicePresence presence_digest = 4;

  // Server time at the moment of RHello, in unix milliseconds.
  // Clients use this to align local clocks for sort order and TTLs.
  int64 server_time_ms = 5;
}

message DevicePresence {
  string device_id = 1;
  PresenceState state = 2;
  int64 last_seen_ms = 3;
  ClientInfo client_info = 4;
}

enum PresenceState {
  PRESENCE_UNKNOWN = 0;
  PRESENCE_OFFLINE = 1;
  PRESENCE_ONLINE  = 2;
  PRESENCE_AWAY    = 3;
}
```

Auth failures (`RError(code=AUTH_INVALID)`, `RError(code=AUTH_EXPIRED)`)
close the session. The client should re-acquire an auth token via
the HTTP API and start a new session.

### 3. Ready

After `RHello`, the session is ready for normal traffic. The
client may now issue subscribes, publishes, catch-ups, and pairing
requests. The server may now push `DDeliver` and `DPresence`.

### Heartbeats

```protobuf
message TPing {
  // Optional client-side timestamp for round-trip latency measurement.
  int64 client_time_ms = 1;
}

message RPing {
  int64 server_time_ms = 1;
  int64 client_time_ms = 2;  // Echoed from request, if provided
}
```

Clients send `TPing` every 30 seconds while idle. The server uses
the heartbeat to refresh the device's presence TTL in Redis. A
session that receives no envelope (pings included) for 90 seconds is
considered abandoned, and the server MUST close it. Only an envelope
resets this idle timer. Carrier frames (WebSocket Ping/Pong, TCP
keepalive) MUST NOT reset it and MUST NOT refresh presence. A client
MUST NOT rely on them to keep a session open; `TPing` is the only
keepalive this protocol defines.

**Registration re-validation.** While a session is Ready, the hub
MUST re-validate the session's registration against current state
(has this device's registration been replaced or removed? has the
account owner revoked it?) at least once every 30 seconds of session
time, whatever the client sends or does not send. Session time is
wall-clock time on the hub's own clock; it does not depend on the
client's clock or on any traffic. A `TPing` also triggers the check
before it is answered. A hub MAY satisfy a `TPing`-triggered check
with one that completed and passed within the previous 5 seconds.

- If a check completes and the registration no longer checks out,
  the hub MUST close the session, answering neither `RPing` nor
  `RError`: any outstanding tag simply never resolves, and the client
  is expected to treat a closed session the same way it treats any
  other drop. The hub MAY push `DSessionRevoked` (a D-message on
  `tag = 0`, not an answer to any T-message) immediately before
  closing.
- A check that cannot complete (for example, because the registration
  store is unreachable) is not a pass. The hub MAY keep the session
  open across such a check and retry, and MAY answer the `TPing` that
  triggered it, but MUST close the session once 60 seconds of session
  time have passed since the last check that completed and passed
  (for a new session, since `RHello`). The hub MUST NOT send
  `DSessionRevoked` when it closes a session only because checks could
  not complete.

This bounds a revoked-but-live session to 30 seconds plus the time one
check takes to complete while the registration store is reachable, and
to 60 seconds while checks cannot complete, even when **no revocation
message reaches the device** and the client sends nothing. That is why
it exists independently of, not
instead of, `DSessionRevoked` below. The push is the immediate path
and normally precedes any re-validation close; the re-validation
close is the bounded fallback that does not depend on delivery. The
two together are an immediate path and a bounded fallback, not two
implementations of the same thing.

---

## Topic operations

### Topic naming convention

Topics are slash-delimited strings, case-sensitive, ASCII only.
Components:

| Prefix | Shape | Purpose |
|---|---|---|
| `account/<account_id>/device/<device_id>` | Targeted | Deliver to one specific device on an account. |
| `account/<account_id>/broadcast` | Fanout | Deliver to all online devices on an account ("carbons"). |
| `account/<account_id>/feed` | Feed | The account's feed (posts + comments, as envelope-typed payloads). |
| `account/<account_id>/mailbox/<name>` | Named mailbox | A named, account-scoped topic that belongs to no device. It is the topic a hub may grant to a restricted device (a bridge or a relay) without opening any device's targeted topic. |
| `dm/<a>/<b>` | Direct message | DMs between two accounts. The two account ids are sorted ASCII-ascending and joined with `/`. |
| `team/<team_id>/...` | Team | **Reserved for v2.5.** Do not use in v1. |

Topic names are validated at subscribe / publish time. Invalid names
return `RError(code=TOPIC_INVALID)`. Every shape not in the table is
invalid, and a hub MUST NOT define shapes of its own. That includes
`account/<account_id>/roster`: a roster topic was considered and
rejected (see "Roster read"), and a hub that still serves one does so
outside this protocol.

Mailbox names:

- `<name>` is 1 to 64 bytes: one or more non-empty segments of
  `[a-z0-9_-]`, joined by `.`. It contains no `/`, no `*`, no
  uppercase letter, no byte outside that alphabet (so no NUL, control
  byte, space, `%` or non-ASCII byte), and no empty segment (so no
  leading, trailing or doubled `.`).
- A hub MUST NOT case-fold, percent-decode or otherwise rewrite a
  mailbox name. `RSubscribe.topic` echoes it exactly. An invalid name
  is refused with `TOPIC_INVALID`, never repaired.
- `account/A/mailbox/x` and `account/A/device/x` are distinct topics.
  Authorization for one never implies the other.
- A mailbox grant is not retroactively limited. A device that may
  subscribe to a mailbox may read its catch-up history up to the
  horizon, including entries published before it was granted. The
  protocol has no not-before. An operator who wants one grants a fresh
  mailbox name, which has no history.
- **Terminology.** In this protocol "channel" means only the carrier's
  secure transport channel (see "WSS binding"). It is never a topic
  kind. `account/<account_id>/channel/...` is not a topic shape and is
  refused with `TOPIC_INVALID`.

Authorization for each topic is enforced server-side. For a device of
the account's ordinary class:

- It may subscribe to its own targeted topic
  `account/<own_id>/device/<own_device_id>` only, not to a sibling
  device's. This rule authorizes by the session's `device_id`, so it
  isolates siblings only for device ids with a registered key. A device
  id with no registered key is unproven (see "Proof-of-possession
  message"), and any holder of an account credential can claim it.
- It may subscribe to `account/<own_id>/broadcast`,
  `account/<own_id>/feed` and every `account/<own_id>/mailbox/<name>`.
- It may subscribe to a `dm/<a>/<b>` topic if its account is
  one of `a` or `b`.
- It may publish to every topic under `account/<own_id>/...`
  (including a sibling's targeted topic) and to
  `dm/<own_id>/<other>`.
- A hub MAY place a device in a restricted class that reaches only the
  mailboxes a hub-side grant names. For such a device every other
  topic, including `broadcast`, `feed`, `dm/...` and every
  `device/...`, is `TOPIC_UNAUTHORIZED`. Grants are hub policy and are
  not carried on the wire. A hub MAY honour a restricted device's grant
  on a `device/...` topic that predates mailbox topics only in a
  compatibility mode its operator enables, and that mode MUST have a
  stated end date no later than public beta.
- `TCatchUp` adds no topic of its own: it reads only the topic of the
  subscription it names. A `subscription_id` resolves only within the
  session that created it. A `THello.resume_token` resume re-creates
  the previous session's subscriptions in the new session, with **new**
  `subscription_id` values, and each one is re-authorized as a
  `TSubscribe` would be; one that fails is not re-created. The previous
  session's ids are invalid in the new session and get
  `SUBSCRIPTION_NOT_FOUND`. v1 carries no list of re-created
  subscriptions, so a client catches up only with a `subscription_id`
  it received in the current session (an `RSubscribe`; see the
  reconnect recipe). When a `TCatchUp` arrives, the hub MUST re-check that the
  session is still authorized to subscribe to that topic (a grant may
  have been narrowed or revoked since `TSubscribe`), and MUST refuse
  with `TOPIC_UNAUTHORIZED` if it is not. The full check order is under
  "Offline catch-up".
- **Tenant scope.** A hub that serves more than one tenant (identity
  realm) scopes the whole topic namespace to the tenant the session
  authenticated into. Byte-identical topics in two tenants are
  different topics and never exchange deliveries, presence or catch-up.
  No topic names a tenant. The tenant identifier's grammar is not
  defined by this protocol.
- Cross-account publishing requires that the recipient has accepted
  a contact relationship (mechanism out of scope for this doc;
  enforced at the HTTP API layer).

### Subscribe

```protobuf
message TSubscribe {
  string topic = 1;

  // Field 2 (since_ms) is RESERVED and MUST NOT be re-used. A
  // subscription is ALWAYS forward-only from the moment it is
  // registered. Recovering messages published before the subscription
  // is TCatchUp's job and TCatchUp's alone (QR-134 ruling, 2026-08-18):
  // there is exactly one catch-up path, not two. See "Offline catch-up" below
  // for the canonical reconnect recipe.
  reserved 2;
  reserved "since_ms";
}

message RSubscribe {
  // Server-issued handle for this subscription. Echoed in DDeliver
  // messages so the client knows which subscription a delivery
  // belongs to.
  string subscription_id = 1;

  // Resolved topic (in case the server canonicalised something).
  string topic = 2;

  // Server time at subscribe. A safe watermark (see "Offline
  // catch-up"): every entry of the topic stamped below it is already
  // readable. A client resumes from its last watermark (this value, or
  // a drained RCatchUp.server_time_ms) as the TCatchUp cursor
  // (server_time_ms, ""), with after_message_id present and empty: never
  // as a bare since_ms, and never from a live delivery's cursor.
  int64 server_time_ms = 3;
}
```

**A subscription is forward-only.** `TSubscribe` begins live delivery from the
instant the hub registers it; it never replays history. This is a deliberate
single-path decision (QR-134): catch-up across a gap is `TCatchUp`, which alone
carries the `limit`/`has_more` pagination and flow control a resuming mobile
client needs. A half-designed `since_ms` on `TSubscribe` would be a second,
unbounded, un-paginated catch-up path racing live delivery — protocol
minimalism forbids two ways to do one thing. The field was declared but silently
ignored by the hub; rather than wire up the inferior path it is removed and its
number reserved.

**Canonical reconnect recipe (normative).** To resume a topic across a
disconnect without a gap and without unbounded replay:

1. `TSubscribe(topic)` — resubscribe first, so live delivery covers everything
   from *now* forward with no gap.
2. `TCatchUp(subscription_id, since_ms = W, after_message_id = "")`, with
   `after_message_id` present and empty, paging on `has_more` until drained
   (see "Paging" under "Offline catch-up"), to recover the backlog between
   `W` and the resubscribe instant. `W` is the client's **last watermark**
   for the topic from before the drop: the `server_time_ms` of the last
   drained `RCatchUp` it fully processed, or the `RSubscribe.server_time_ms`
   of the subscription that dropped if it caught up from nowhere earlier. A
   client MUST resume from its last watermark, never from a live delivery's
   `(server_time_ms, message_id)`: on a hub with several writers, an entry
   stamped earlier can be written after a later one was delivered live.
   Entries the client already processed come back and collapse in step 3.
   A client MAY advance its watermark at any time by draining a
   `TCatchUp`. A client that has processed nothing on the topic and wants
   none of its history sends no `TCatchUp`.
3. **Deduplicate on the hub-assigned `message_id`** (the ULID), which is stable
   across both paths. The window between last-seen and resubscribe may be
   delivered by *both* catch-up and live delivery; `message_id` dedup makes the
   overlap harmless. This is why client- and hub-side dedup (see `client_message_id`
   under Publish) is load-bearing, not optional — subscribe-then-catch-up is only
   correct because duplicates collapse on a stable id.

A successful `TSubscribe` returns a `subscription_id` that the
server uses in subsequent `DDeliver` messages. Multiple subscriptions
to the same topic are allowed and return distinct `subscription_id`s
(useful for SDK consumers that wire two independent handlers). A
repeated `TSubscribe` never reuses an id. Each subscription receives
every delivery on its topic, so a client subscribed twice receives
duplicates and deduplicates by `message_id`.

### Unsubscribe

```protobuf
message TUnsubscribe {
  string subscription_id = 1;
}

message RUnsubscribe {
  // Empty on success.
}
```

After `RUnsubscribe`, the server stops pushing `DDeliver` messages
for that subscription_id. Any DDeliver already in flight may still
arrive at the client; the client should ignore deliveries for
unknown subscription_ids.

### Publish

```protobuf
message TPublish {
  string topic = 1;

  // Opaque payload. The hub does not interpret payload bytes.
  // For E2E-encrypted topics this is ciphertext; the cleartext
  // structure is defined by the application layer (e.g. feed
  // posts, DMs, presence-rich-state, file-transfer signaling).
  bytes payload = 2;

  // Optional client-assigned message id for deduplication on
  // retry. If omitted, the server assigns one. Deduplication is
  // scoped to (account_id, client_message_id) and held in Redis
  // with a 10-minute TTL — NOT scoped to the session. This is
  // deliberate: the case a client_message_id exists to handle is
  // "session dropped mid-publish, client doesn't know if it
  // landed, starts a new session, retries." A
  // session-scoped dedup would miss exactly that case. If a
  // TPublish arrives whose (account_id, client_message_id) the hub
  // has seen within the TTL window, the hub returns the original
  // RPublish (same message_id, same server_time_ms) instead of
  // publishing again. Outside the TTL window, a repeat is treated
  // as a new publish.
  optional string client_message_id = 3;

  // Optional payload type hint for client-side routing. Not
  // interpreted by the hub. Convention:
  //   "post" — feed post
  //   "comment" — feed comment
  //   "dm" — direct message
  //   "presence_rich" — extended presence state
  //   "signal" — WebRTC signaling for file transfer (v1.5+)
  //   "bitchain_ref" — Bitchain manifest reference, payload contains
  //                    a bitchain:// URI or serialised manifest pointer
  //                    (v1.5+; see file transfer note below)
  optional string payload_type = 4;
}

message RPublish {
  // Server-assigned message identifier: a ULID generated by the
  // hub. ULID gives time-ordered, globally-unique ids with no
  // cross-instance coordination (unlike a per-topic counter, which
  // would be a coordination point across hub instances behind
  // Redis). Globally unique, not merely per-topic.
  string message_id = 1;

  // Server-assigned timestamp (unix ms UTC). The sort key: a topic
  // is ordered by (server_time_ms, message_id), so the ULID is the
  // tiebreaker when two messages share a millisecond. The ULID's
  // embedded time is not used for ordering and may differ from
  // server_time_ms; clients never parse a ULID to sort.
  int64 server_time_ms = 2;
}
```

The hub does not read payload contents. All payload interpretation
happens at the application layer in agents and SDKs. This is the
load-bearing decision that makes the hub an opaque relay; see the
project brief at `agents/projects/quickring.md` for the locked E2E
stance.

> **`client_message_id` idempotency is part of the wire contract, and it is
> enforced, not advisory (QR-118).** The de-duplication behaviour above — a
> `TPublish` whose `(account_id, client_message_id)` the hub has seen within the
> 10-minute window returns the *original* `RPublish` (same `message_id`, same
> `server_time_ms`) rather than publishing again — is a protocol guarantee
> clients build retry logic on, not an optional optimisation. It MUST be
> implemented before any E2E (E1) topic goes live: once payloads are ciphertext,
> each retry carries a *fresh nonce and therefore distinct ciphertext bytes*, so
> no subscriber and no catch-up consumer can collapse a duplicate by payload
> comparison — `(account_id, client_message_id)` becomes the only surviving
> dedup key in the system. **Normative concurrency requirement:** the guarantee
> MUST hold for *concurrent* retries, not only sequential ones. The hub MUST
> claim `(account_id, client_message_id)` **atomically before** assigning a
> `message_id` or relaying (e.g. Redis `SET NX`); the claim's winner publishes
> and records its `RPublish` under the key, and every loser reads back that
> stored `RPublish`. Publishing first and recording the dedup key afterward
> reopens the duplicate under a two-client race — the same first-write-ordering
> failure class as ADR-0004's device-0 provisioning, and it must be tested with
> genuinely concurrent publishes, not a sequential happy path.

---

## Server-pushed messages

### DDeliver

The server pushes `DDeliver` whenever a message lands on a topic
the client is subscribed to.

```protobuf
message DDeliver {
  // Which subscription this delivery satisfies.
  string subscription_id = 1;

  // The topic the message was published to (may be redundant with
  // the subscription, but explicit for SDK debugging).
  string topic = 2;

  // Server-assigned message id (matches the RPublish from the sender).
  string message_id = 3;

  // Sender's device id. Useful for filtering "my own" messages
  // on broadcast topics where the sender also receives the delivery.
  string sender_device_id = 4;

  // Sender's account id.
  string sender_account_id = 5;

  // Server timestamp the message was published (sort key within topic).
  int64 server_time_ms = 6;

  // The opaque payload bytes from the publisher.
  bytes payload = 7;

  // Echoed payload_type hint from publisher, if any.
  optional string payload_type = 8;
}
```

Tag is always `0`. Clients do not respond to DDeliver.

### DPresence

The server pushes `DPresence` whenever the presence state of a
device the client is "watching" changes. In v1, every client
automatically watches presence for all other devices on its own
account; cross-account presence subscriptions are a v2 feature.

```protobuf
message DPresence {
  string device_id = 1;
  string account_id = 2;
  PresenceState state = 3;
  int64 last_seen_ms = 4;

  // Only populated when state transitions to ONLINE.
  optional ClientInfo client_info = 5;
}
```

Tag is always `0`.

### DSessionRevoked

The server pushes `DSessionRevoked` to a device whose session has
been administratively invalidated — its registration was replaced
(a key rotation, e.g. device-0 recovery) or an account owner revoked
it. Sent **immediately before** the server closes that device's
session, whether that close follows the revocation directly (the
normal, immediate path) or follows a re-validation check that
completed and found the registration no longer valid (the fallback
under "Heartbeats", where the push is optional), so a client that
receives it can tell a deliberate revocation apart from a transient
network drop and respond accordingly (surface it to the user; do not
silently reconnect with the same credentials). A hub MUST NOT send it
when it closes a session only because re-validation checks could not
complete.

```protobuf
message DSessionRevoked {
  string device_id = 1;
  string account_id = 2;
  SessionRevokeReason reason = 3;
  int64 revoked_at_ms = 4;
}

enum SessionRevokeReason {
  SESSION_REVOKE_REASON_UNKNOWN = 0;
  REVOKED_BY_OWNER = 1;  // an account owner explicitly revoked this device
  DEVICE_REMOVED = 2;    // the device's registration was replaced or removed
  SESSION_EXPIRED = 3;   // reserved; no active producer in v1
}
```

Tag is always `0`. `reason` is deliberately a closed enum, not a
free-text field — nothing about *why* beyond the enum value belongs
on this push (redaction discipline: this push crosses the same
hub-plaintext relay as everything else in v1).

A device is not guaranteed to receive this push — it may be offline
at the moment of revocation, or the push itself may be dropped. The
hub-clocked registration re-validation described under "Heartbeats"
above is the bound for that case: at most one 30-second
re-validation interval plus the time one check takes (60 seconds
while checks cannot complete),
whether or not the client sends anything,
rather than an unbounded window. `DSessionRevoked` is the immediate
path; the re-validation is the fallback that does not depend on
delivery.

See `dlockamy/vault: wiki/decisions/quickring-capability-model-fuchsia.md`
§6.2 and `wiki/decisions/quickring-protocol-security-roadmap.md` §5 for
why revocation needs both a push and a hub-clocked fallback:
distributed revocation has no equivalent of a kernel-mediated handle
close, so delivery of the push can never be assumed.

---

## Offline catch-up

```protobuf
message TCatchUp {
  // The subscription to catch up. Implies the topic. Resolves only within
  // the session that created it; the hub re-checks its authorization on
  // every TCatchUp (see "Checks" below).
  string subscription_id = 1;

  // The time half of the cursor. Without after_message_id: receive
  // messages with server_time_ms > since_ms. With it: see field 4.
  int64 since_ms = 2;

  // Maximum messages to return in this batch. 0 means no client
  // preference: the hub uses its own page size, at least one delivery.
  // The server may return fewer. If more remain, RCatchUp signals
  // has_more = true. The next cursor is set by "Paging" below.
  uint32 limit = 3;

  // The id half of the cursor. When present, the cursor is the pair
  // (since_ms, after_message_id), exclusive: receive messages whose
  // (server_time_ms, message_id) is greater. The empty string sorts
  // below every id, so (T, "") means server_time_ms >= T. A value that
  // is neither empty nor a canonical ULID is CATCHUP_CURSOR_INVALID.
  // Presence is significant: absent and "" are different cursors.
  optional string after_message_id = 4;
}

message RCatchUp {
  // Replayed deliveries. Same shape as DDeliver. The client should
  // process these identically to live deliveries — the SDK is
  // expected to unify the two paths.
  repeated DDeliver deliveries = 1;

  // True if more messages below the safe watermark matched than this
  // batch holds.
  bool has_more = 2;

  // The hub's safe watermark for this page. It is the next cursor ONLY
  // when has_more is false; see "Paging" below.
  int64 server_time_ms = 3;

  // True iff the hub applied TCatchUp.after_message_id. False when the
  // request carried no after_message_id. A hub that predates field 4
  // never sets it, so the client learns that its cursor was read as
  // since_ms alone.
  bool cursor_applied = 4;
}
```

**Order.** A topic's catch-up log is totally ordered by the pair
`(server_time_ms, message_id)`. `message_id` is compared byte-wise in
canonical ULID form: 26 Crockford base32 characters, uppercase, with a
first character from `0` to `7` (a higher one overflows 128 bits). That
is the only form a hub emits, and any other non-empty
`after_message_id` is `CATCHUP_CURSOR_INVALID`. Order follows the pair, not the time
embedded in the ULID, which may differ from `server_time_ms`, so a hub
needs no monotonic ULID generator. The hub
returns entries strictly greater than the cursor, oldest first, at
most `limit`. `after_message_id` need not name a stored entry, so a
cursor stays valid after the entry it names is pruned.

**Cursor presence is significant.** An absent `after_message_id` is the
legacy cursor `server_time_ms > since_ms`. A present, empty one is the
pair `(since_ms, "")`, which includes entries stamped exactly at
`since_ms`. An implementation MUST preserve proto3 `optional` presence
for this field: a library that drops it would turn the drained cursor
`(W, "")` into `> W`, and skip every entry stamped exactly at `W`.

**Checks, in order.** A hub answering a `TCatchUp` checks:

1. The session: a `subscription_id` that this session did not create
   gets the same `SUBSCRIPTION_NOT_FOUND` as one that does not exist.
2. Authorization: the re-check under "Topic naming convention",
   `TOPIC_UNAUTHORIZED`.
3. The cursor format: `CATCHUP_CURSOR_INVALID`.
4. The horizon: `CATCHUP_HORIZON_EXCEEDED`.

**Paging (normative).**

- When `has_more` is true, the next cursor is the **last delivery's**
  `(server_time_ms, message_id)`. Do not use `RCatchUp.server_time_ms`
  here: it is later than the undelivered backlog and would skip it.
- When `has_more` is false, the page is drained. The next cursor is
  `(RCatchUp.server_time_ms, "")`.
- If `cursor_applied` is false although the client sent
  `after_message_id`, the hub is older than field 4. The client then
  re-issues that request, and sends every later one, with `since_ms`
  set to the time half of its cursor minus 1 and no
  `after_message_id`, and deduplicates on `message_id`. This is safe
  unless more than `limit` entries on one topic share one millisecond.
  A client that gets a page with no new `message_id` stops paging and
  reports the gap. A client MAY keep using this fallback for the rest
  of the session.

**Safe watermark (hub obligation).** A hub's safe watermark `W` is a
time such that every entry with `server_time_ms` below `W` is already
readable by catch-up. On **every** page, not only the last, the hub
computes `W` when it reads, returns only entries stamped below `W`, sets
`has_more` only if more such entries remain, and reports `W` as
`RCatchUp.server_time_ms`. Every cursor a client takes from a page is
then below that page's `W`, so no entry can later appear behind it.

- A single-process hub that stamps and writes each entry in one step
  that catch-up reads cannot see half-done takes `W` as a **fresh stamp**
  drawn at the read from the same clock that stamps publishes (never the
  last stamp it issued, and never another clock). That clock never goes
  backwards, so no entry can be stamped below `W` after `W` is given
  out. An entry stamped exactly `W` later is still returned, because the
  next cursor `(W, "")` means `>= W`.
- A hub that runs several processes over one store, or that stamps
  before it writes, uses a value no later than the oldest stamp any of
  its writers has issued and not yet written.

How a hub tracks this is implementation. The pair cursor fixes the loss
at a page boundary; only the watermark fixes the loss of an entry
stamped earlier but written later. `RSubscribe.server_time_ms` is a
safe watermark in the same sense.

**Horizon.** The server's short-TTL message store (DynamoDB) retains
messages for **7 days** in v1. `TCatchUp` with `since_ms` older than 7
days returns `RError(code=CATCHUP_HORIZON_EXCEEDED)` and the client
should treat its local state as authoritative going forward. The
horizon is judged on `since_ms` alone, against the clock that stamps
`server_time_ms`, not a separate store clock.

**History is the topic's, not the subscriber's.** Catch-up returns what
the subscription's topic retains within the horizon, whenever the
subscription or the device's authorization began. History older than
the horizon is not the hub's to serve. Moving it between devices, end to
end, is a future item and is not specified in this revision (see
"What's deliberately not in v1").

---

## Device pairing

Pairing is the multi-step interaction that adds a new device to an
existing account. It's the "scan a QR code, done" experience from
the brief, and the most complex flow in v1. Modeled after 9P's
`Twalk`: one message type with multiple step kinds, carrying a
server-issued session id across steps.

### First-account bootstrap is out of scope

Pairing adds a device to an account that **already has** at least one
trusted device. How the *first* device on a brand-new account comes
to exist is deliberately **not** part of this protocol — there is no
device to pair from, so the wire stays silent on it and keeps the
standard vendor-neutral. An implementation is free to bootstrap the
first device however it likes (e.g. self-issuing account keys
locally). The first device then looks like any other account device
to the wire, and all subsequent devices join through ordinary
pairing.

Quickring (the hosted product) bootstraps via an operator-held
**"device 0"** provisioned at web/API signup: device 0 holds the
account's first key and plays the existing-device role in the
ordinary pairing flow for the user's first real device, and doubles
as a user-controllable recovery anchor. That is a deployment choice
above the protocol, recorded in **ADR-0004**; the wire below is
unchanged.

### The flow

```
Existing device                   Hub                   New device
───────────────                   ───                   ──────────
TPair(step=INITIATE) ──────────────►
                  ◄──────────── RPair(pair_session_id, qr_payload)
[displays QR code]

                                                       [scans QR;
                                                        extracts
                                                        pair_session_id
                                                        and bootstrap
                                                        endpoint]

                                                       (establishes a
                                                        carrier session)
                                                       TVersion / RVersion
                                                       (no THello — paired
                                                        identity is being
                                                        established here)

                                  ◄──────────────────  TPair(step=CLAIM,
                                                              pair_session_id,
                                                              new_device_pubkey,
                                                              new_device_sealing_pubkey,
                                                              sealing_binding_sig,
                                                              proposed_device_info)
                                  ──────────────────►  RPair(step=CLAIMED)
                                                       [terminal response to
                                                        the CLAIM tag; new
                                                        device now waits for
                                                        a DPairResult push]
                  ◄──────────── DPairClaim
                                  (notify existing
                                   device of claim;
                                   carries both keys
                                   and the reserved
                                   new_device_id)
[displays "Pair
 this device?"
 prompt with
 fingerprint over
 BOTH of the new
 device's keys]

TPair(step=APPROVE,
      pair_session_id,
      attestation_signature,
      signed_at_ms) ──────────────►
                  ◄──────────── RPair(step=COMPLETE)
                                  (terminal response to
                                   the APPROVE tag)
                                  ──────────────────►  DPairResult(approved,
                                                              account_credentials,
                                                              device_id)
                                                       [persists creds,
                                                        starts a fresh
                                                        session, sends
                                                        THello]
```

The key discipline point: the new device's `TPair(CLAIM)` gets an
**immediate** terminal `RPair(CLAIMED)` — it does not block waiting
for a human to approve on the other device. Approval (or rejection,
or timeout) arrives later as a `DPairResult` server-push on
`tag = 0`. This keeps the "one T, one R" rule intact: no request is
ever left hanging on human latency, and no tag ever receives two
responses. `DPairClaim` (to the existing device) and `DPairResult`
(to the new device) are both D-messages, defined below.

### TPair / RPair shape

```protobuf
message TPair {
  PairStep step = 1;
  oneof step_body {
    TPairInitiate initiate = 2;
    TPairClaim    claim    = 3;
    TPairApprove  approve  = 4;
  }
}

enum PairStep {
  PAIR_STEP_UNKNOWN  = 0;
  PAIR_STEP_INITIATE = 1;  // From existing device: start a pairing
  PAIR_STEP_CLAIM    = 2;  // From new device: claim the pair session via the QR payload
  PAIR_STEP_APPROVE  = 3;  // From existing device: approve the claim
}

message TPairInitiate {
  // Optional human-readable label for the pairing session, shown
  // in logs ("Pairing initiated from MacBook Pro").
  string label = 1;
}

message TPairClaim {
  // The pair_session_id encoded in the QR code.
  string pair_session_id = 1;

  // The new device's freshly-generated Ed25519 identity public key
  // (32 bytes). Used by the existing device to display a fingerprint
  // for confirmation.
  bytes new_device_pubkey = 2;

  // Self-reported device info.
  ClientInfo client_info = 3;

  // Proposed human-readable device name ("Doug's iPad").
  string proposed_device_name = 4;

  // --- F7 additions (encryption.md §5.3) ---

  // The new device's X25519 *sealing* public key (32 bytes, RFC 7748
  // encoding). This is the key a content key or a sealed secret is
  // later addressed to. It is carried here, in the claim, for one
  // reason: so that the approver's attestation signature covers it.
  // A sealing key that arrives after the attestation has no path back
  // to the human tap, and the only thing asserting it would then be
  // the hub — which is the substitution attack the attestation exists
  // to prevent, at the layer where substitution buys plaintext.
  bytes new_device_sealing_pubkey = 5;

  // The device's own Ed25519 signature binding the sealing key above
  // to its identity key (encryption.md §3.2, context string
  // "qr-sealing-binding-v1"). 64 bytes.
  bytes new_device_sealing_binding_sig = 6;

  // The `created_at_ms` that is INSIDE the binding signature's signed
  // material. Carried explicitly because a signature over a timestamp
  // nobody transmits can never be verified by anyone.
  int64 sealing_created_at_ms = 7;
}

message TPairApprove {
  string pair_session_id = 1;

  // Ed25519 signature by an existing-device signing key, proving the
  // user on the existing device approved. What it signs depends on
  // the attestation version (below):
  //   v1 — the bare 32-byte new_device_pubkey, no domain separation.
  //   v2 — the domain-separated material of encryption.md §5.3.
  bytes signature = 2;

  // F7. The approver's own signing timestamp, which is *inside* the v2
  // signed material and therefore cannot be supplied by the hub after
  // the fact. Ignored for a v1 approval.
  int64 signed_at_ms = 3;
}

message RPair {
  PairStep step = 1;

  oneof step_body {
    RPairInitiated initiated = 2;  // → existing device, response to INITIATE
    RPairClaimed   claimed   = 3;  // → new device, response to CLAIM
    RPairComplete  complete  = 4;  // → existing device, response to APPROVE
  }
}

message RPairInitiated {
  // Server-issued session id; encoded into the QR shown by the
  // existing device. Short-lived (60 seconds).
  string pair_session_id = 1;

  // QR payload to display. Includes: pair_session_id, the hub's
  // bootstrap endpoint, and a short-lived single-use bootstrap
  // credential. Encoded as a URL: quickring://pair?...
  string qr_payload = 2;

  // Server-side TTL for the pair session, in unix ms.
  int64 expires_at_ms = 3;
}

message RPairClaimed {
  // Terminal response to the new device's TPair(CLAIM). Acknowledges
  // the claim was registered; it does NOT carry credentials. The
  // actual approval happens out of band on the existing device and
  // arrives later as a DPairResult push (see below). This split is
  // what keeps the "one T, one R" rule intact — the CLAIM tag is
  // resolved immediately, not held open across human latency.
  string pair_session_id = 1;

  // When the pair session expires if no approval arrives. After
  // this, the new device should expect a DPairResult with
  // outcome = OUTCOME_TIMEOUT (or simply give up).
  int64 expires_at_ms = 2;
}

message RPairComplete {
  // Terminal response to the existing device's TPair(APPROVE).
  // Confirms the hub accepted the approval and has dispatched (or
  // will dispatch) credentials to the new device via DPairResult.
  // The pair session is now closed.
  string new_device_id = 1;
  string new_device_name = 2;
}

message DPairClaim {
  // Pushed to existing device(s) on the account when a new device
  // claims a pair session. Lets the existing device prompt the
  // user with the new device's fingerprint and proposed name.
  // Tag is always 0.
  string pair_session_id = 1;
  bytes new_device_pubkey = 2;
  string proposed_device_name = 3;
  ClientInfo new_device_client_info = 4;

  // --- F7 additions (encryption.md §5.3) ---

  // Relayed verbatim from TPairClaim. The hub neither mints nor
  // rewrites these; it is a relay for them, exactly as it is for
  // new_device_pubkey. Empty (zero-length / zero) when the claiming
  // device predates F7 — that is a v1 pairing.
  bytes new_device_sealing_pubkey = 5;
  bytes new_device_sealing_binding_sig = 6;
  int64 sealing_created_at_ms = 7;

  // F7. The device id the hub has RESERVED for this claim.
  //
  // Minted at CLAIM rather than at APPROVE, which is a change from v1's
  // ordering, because `new_device_id` is inside the v2 attestation
  // material the approver signs — and the approver signs before the hub
  // would otherwise have minted it. A reserved id is not a registered
  // device: nothing is written to the device roster until APPROVE
  // succeeds, and an unapproved session is deleted with its reservation.
  // Empty on a v1 pairing.
  string new_device_id = 8;
}

message DPairResult {
  // Pushed to the NEW device to report the final outcome of a
  // pairing it claimed. This is the asynchronous counterpart to
  // RPairClaimed: the new device received an immediate RPairClaimed
  // for its CLAIM tag, then waits for this push. Tag is always 0.
  string pair_session_id = 1;

  PairOutcome outcome = 2;

  // Populated only when outcome == OUTCOME_APPROVED. These are the
  // credentials the new device persists and uses for its first
  // THello in a fresh session.
  optional PairCredentials credentials = 3;
}

enum PairOutcome {
  OUTCOME_UNKNOWN  = 0;
  OUTCOME_APPROVED = 1;  // Existing device approved; credentials present
  OUTCOME_REJECTED = 2;  // Existing device declined the pairing
  OUTCOME_TIMEOUT  = 3;  // Pair session expired before approval
}

message PairCredentials {
  string device_id = 1;
  string account_id = 2;
  string bearer_token = 3;  // For the new device's first THello
  bytes  resume_token = 4;
}
```

### Pairing security notes

- The QR payload contains a bootstrap credential that allows
  *only* a `TPair(CLAIM)` against the named pair_session_id. It is
  not a general auth token.
- The pair session expires after 60 seconds. If the new device
  doesn't claim in time, the existing device must restart pairing.
- Approval requires a signature from an existing-device key, not
  just a UI tap. This prevents a hub compromise from completing
  pairings without user consent on a trusted device.
- The new device's public keys are the trust anchor for E2E message
  encryption. The fingerprint shown on the existing device during
  APPROVE is the user's last line of defence against a hub-mediated
  attacker, and under F7 it is computed over **both** keys — see
  "The fingerprint" below.

### The pairing attestation — v1 and v2

The approver's signature is not thrown away after it is checked; it is
persisted as a **pairing attestation**, the record that device X
approved device Y. A chain of these, terminating at the household
authority root, is what lets a client learn a peer's public key
without taking the hub's word for it.

There are exactly two attestation versions, and an implementation
**MUST** be able to tell them apart without inferring it from which
fields happen to be present.

**v1 — identity key only.** The signed material is the bare 32-byte
`new_device_pubkey`, with no context string and no length prefix. It
covers the Ed25519 identity key and nothing else. **A v1 attestation
means no sealing-key attestation exists** — not a weaker one, none.
It cannot be upgraded: the approver signed material that did not
contain the sealing key and cannot be asked to re-sign the past.

**v2 — identity key and sealing key, domain-separated.** The signed
material is:

```
attestation_sig = Ed25519_sign(
    approver_identity_sk,
      "qr-pair-attest-v2"                  // 17-byte ASCII context
    ‖ 0x00                                 // domain separator terminator
    ‖ len16(new_device_id) ‖ new_device_id_utf8
    ‖ new_device_ed25519_pubkey            // 32 bytes
    ‖ new_device_x25519_pubkey             // 32 bytes
    ‖ be64(signed_at_ms)
)
```

`len16` is a big-endian `uint16` byte length; `be64` is a big-endian
64-bit two's-complement encoding of the signed `int64`. Every
variable-length field is length-prefixed, and the context string plus
its `0x00` terminator are mandatory. They are not decoration: v1
signs a bare 32-byte Ed25519 public key, and once a *second* 32-byte
signature material exists in the system (the sealing key), an
undomain-separated signature produced for one purpose can be presented
as a signature for the other.

**Which version applies is a property of the pair session, never a
claim made by a message.** If the CLAIM carried a sealing key, the
approval is v2 and is verified as v2; if it did not, the approval is
v1. There is deliberately no "attestation version" field on
`TPairApprove` — a client-asserted version would let a claim with no
sealing key be approved as though it had one.

A hub that stripped the sealing key out of `DPairClaim` would cause the
approver to produce a v1 attestation. That is a **denial**, not a
downgrade: the resulting device has no sealing-key attestation, so
under the fail-closed rules below nothing is ever wrapped to it. This
is the intended behaviour, and it is why stripping buys an attacker
nothing.

**Fail closed. Normatively:**

- A roster entry that fails any check MUST be treated as **absent**,
  not as degraded. No wrap is produced for it, no seal is addressed to
  it, no content key reaches it.
- Failure MUST NOT fall back to trusting the hub-served value.
- Failure MUST NOT fall back to publishing in plaintext.
- An unknown attestation version, an unknown context string, or an
  unrecognized key encoding MUST deny. Never "try anyway."
- A device with no attestation at all MUST be treated as unverifiable
  and therefore not wrappable.

### The fingerprint

Shown on the existing device during APPROVE, and on the new device's
own screen, for the human to compare. Under F7 it covers both keys,
so that the thing the human compares is the thing the signature
covers:

```
fingerprint = SHA-256(
      "qr-device-fingerprint-v1" ‖ 0x00
    ‖ ed25519_pubkey ‖ x25519_pubkey
)  →  first 20 bytes, RFC 4648 base32 (uppercase, unpadded),
      rendered in groups of 4 characters
```

20 bytes is 32 base32 characters, rendered as 8 groups of 4.

A device with no sealing key cannot have a v2 fingerprint computed for
it — there is nothing to hash in the second position, and substituting
zeros would make two different devices display the same string. Such a
device is a v1 pairing and is displayed with the legacy identity-only
rendering; implementations MUST NOT pad, zero-fill, or otherwise
manufacture a sealing key to force a v2 fingerprint.

### Conformance vector

Every binding MUST reproduce these bytes exactly. This vector is the
conformance contract for the v2 attestation material and the
fingerprint; a binding that produces different bytes is broken,
regardless of whether it interoperates with any particular hub build.

```
new_device_id            = "0191d2c8-0000-7000-8000-000000000001"  (36 bytes)
new_device_ed25519_pubkey = 32 bytes, 0x01 repeated
new_device_x25519_pubkey  = 32 bytes, 0x02 repeated
signed_at_ms              = 1755300000000

v2 attestation material (SHA-256 of the material bytes):
  SHA-256 = 0b622adde23708d5569aa4cd78e1b2ef85c19a61f9c5af3baa1596261c50f602
  (the material itself is 128 bytes)

fingerprint over the two keys above:
  JMCQ VBQD JJHJ HDZI NA37 OVDU 6SW2 T4NV
```

The E2E key management story is detailed in a sibling document,
`docs/encryption.md` — normative for key management, content
confidentiality, and the sealed-payload primitive. F7, described
above, is the wire half of that document's §5.3.

---

## Roster read

Pairing produces attestations. The **roster read** is how one device
gets to see another's — the wire path that delivers one device's
public keys to another so that a content key can be wrapped to it.
It is the wire half of `encryption.md` §5.4, which stays normative
for the trust rules; this section is normative for the wire shape.

A device learns a peer's public keys by asking the hub for the
peer's roster entry and then **verifying that entry against the
household authority root it already holds**. The hub is a
**directory**, never an **authority**: it stores and returns records
it cannot forge.

`TRoster` is a request and `RRoster` is its single terminal
response, exactly like every other T/R pair — one T, one R, same
tag. There is no roster push in v1 (see "What's deliberately not in
v1").

### TRoster / RRoster

```protobuf
message TRoster {
  // Device ids to fetch. EMPTY MEANS THE WHOLE ROSTER for this
  // session's account.
  repeated string device_ids = 1;
}

message RRoster {
  // One entry per device the hub could answer for. A requested
  // device id with no entry is ABSENT, not an error.
  repeated RosterEntry entries = 1;

  // The household authority root every attestation chain in this
  // reply must terminate at, and — where the household has been
  // through the device-0 handoff — the transition attestation that
  // authorizes it.
  bytes household_authority_root_pubkey = 2;
  optional TransitionAttestation authority_transition = 3;

  // True only when the WHOLE-ROSTER form was cut short. Never true
  // for a request that named device_ids explicitly.
  bool truncated = 4;

  int64 server_time_ms = 5;
}

message RosterEntry {
  string device_id = 1;

  // Ed25519 identity key. Always present.
  bytes ed25519_pubkey = 2;

  // X25519 sealing key and its binding. All three present, or all
  // three absent.
  bytes x25519_pubkey         = 3;
  bytes sealing_binding_sig   = 4;
  int64 sealing_created_at_ms = 5;

  // The F6/F7 pairing attestation, verbatim as the approver signed
  // it.
  optional PairingAttestation attestation = 6;
}

message PairingAttestation {
  uint32 version            = 1;  // 1 or 2; unknown DENIES
  string approver_device_id = 2;
  bytes  approver_pubkey    = 3;  // as it stood AT SIGNING TIME
  bytes  signature          = 4;
  int64  signed_at_ms       = 5;
}

message TransitionAttestation {
  string approver_device_id              = 1;  // "device-0" today
  bytes  approver_pubkey                 = 2;  // the OLD root
  bytes  household_authority_root_pubkey = 3;  // the NEW root
  bytes  signature                       = 4;
  int64  signed_at_ms                    = 5;
}
```

**There is deliberately no `account_id` on `TRoster`.** The account
is the session's, established at `THello` and proved against
`RVersion.hello_challenge`. Accepting one from the request would be
an authorization decision taken from client-supplied data, which is
the shape of every cross-tenant read bug ever written. The same rule
runs in the other direction: `TransitionAttestation` carries no
`account_id` either, even though the account id is *inside* the
material its signature covers — the verifier reconstructs it from
the session (`RHello.account_id`), never from the reply, so the hub
cannot choose the domain its signature is checked in.

`TransitionAttestation.approver_device_id` is **not** covered by
that signature. It is a diagnostic label, never an authenticated
assertion.

`PairingAttestation.version` is a `uint32` rather than an enum on
purpose. The rule is *deny on unknown*, not *map unknown onto a
default* — and an unknown enum value decodes to zero in most
bindings, losing exactly the number a denial needs to log.

### The attestation does not repeat the keys it signs

`PairingAttestation` carries the signature and the signer. It does
**not** carry its own copy of `new_device_pubkey` or
`new_device_x25519_pubkey`. The verifier reconstructs the v2 signed
material (see "The pairing attestation — v1 and v2" above) from the
**entry's own** `device_id`, `ed25519_pubkey` and `x25519_pubkey`.

This is the load-bearing property of the whole design: **a hub that
substitutes a key into a `RosterEntry` necessarily breaks the
signature it is serving in the same message.** No consistent lie is
available to it. If the attestation carried its own copy of the
keys, a hub could serve a matched (attested-key, substituted-key)
pair and leave the verifier to notice a discrepancy it may not have
been written to check. **Do not add those fields back for
"completeness."** If a review ever sees the attestation carrying its
own copy of the keys, that is the bug.

### What the hub can and cannot do in this role

**It CAN:** withhold an entry or the whole roster; serve a stale
entry or roll back to an earlier one; delay, reorder, or refuse; and
observe *which device asked about which device* — the wrap graph,
already a known metadata leak (`encryption.md` §8.2).

**It CANNOT:** substitute a key; fabricate a device (there is no
approver signature chaining to this household's root); transplant an
attestation from another household (its approver chains to *that*
household's root); upgrade a v1 attestation to v2 (different signed
material, and the approver cannot be asked to re-sign the past); or
make a stripped sealing key look present (all-three-or-none, and a
v1 attestation is a **denial** rather than a downgrade).

**Withholding and staleness are denial, not substitution.** That is
the honest boundary of this design, and it is the boundary of every
key directory without a transparency log. Forcing a directory to
*prove* freshness is the key-transparency problem, which is out of
scope for v1 and is named here rather than papered over.

### Normative rules

**Fetch before wrap.**

> A roster entry **MUST NOT** be taken from any cache when it is
> being used to produce a wrap or a seal. The `TRoster` → verify →
> wrap sequence is one act.

Caching an entry for display, for a device list, for a fingerprint
screen, or as an intermediate in a chain being verified is fine.
Caching it to decide where a content key goes is forbidden. This is
stated instead of a staleness TTL because every such number is
arbitrary and every arbitrary number is eventually raised by whoever
is debugging a slow test. The cost is one round trip at the moment a
human is already tapping Approve, once per device, ever.

It also closes the one security-relevant staleness case: a device
removed from the account yesterday must not receive today's content
key because someone's cache still lists it. A cooperative hub
answers correctly; a hostile hub can only withhold, which fails
closed.

**Truncation is not absence.**

> `truncated = true` **MUST NOT** be used to conclude anything about
> a device that is not present in the reply.

A wrap decision **MUST** rest on either a reply to a request that
named `device_ids` explicitly, or a whole-roster reply with
`truncated = false`. "I asked for the roster, that device wasn't in
it, therefore it isn't paired" is exactly the reasoning a truncated
reply invalidates, and exactly the reasoning that drops a device out
of a household's key set.

**Fetch the whole roster when you are about to wrap (SHOULD).** A
`TRoster(device_ids = ["B"])` discloses to the hub that A is about
to seal something to B. Requesting the whole roster hides the
target. If the reply comes back `truncated`, the client falls back
to the explicit form and accepts the disclosure — stated as a trade
rather than hidden, though at realistic household sizes truncation
does not fire.

A partial answer is a success, not a failure: a requested device id
with no entry is simply absent from `entries`, and the request still
returns `RRoster`, never an `RError`.

### What a reader MUST verify, in order

Failing closed at each step. This list is reproduced from
`encryption.md` §5.4.5, which remains normative for it.

1. `household_authority_root_pubkey` equals the root this device
   already holds. If it does not, and `authority_transition` is
   present, verify the transition attestation under the *old* root
   and accept the new root only through it. A root that arrives with
   no chain to a root already held **MUST** deny; a new root is
   never accepted on the hub's word.
2. For each entry, `attestation` is present. Absent → the device is
   unverifiable → treat as absent.
3. `attestation.version` is a version this implementation supports.
   Unknown → deny. Never trial-verify against each known material in
   turn.
4. `attestation.approver_pubkey` belongs to a device whose own chain
   terminates at the household authority root, accepting the
   transition where the chain crosses the handoff. Unterminated →
   deny.
5. `attestation.signature` verifies under `approver_pubkey` over the
   material for its version, **reconstructed from this entry's own
   `device_id`, `ed25519_pubkey` and `x25519_pubkey`**. Mismatch →
   deny.
6. If a sealing key is to be used: all three sealing fields are
   present, and `sealing_binding_sig` verifies under this entry's
   `ed25519_pubkey` over the `encryption.md` §3.2 material including
   `sealing_created_at_ms`. Missing or failing → the entry has no
   usable sealing key → no wrap.
7. For a **v1** attestation, step 6 is not sufficient: a v1
   attestation does not cover the sealing key, so the binding proves
   only that the device asserted the key to itself, not that a human
   approved it. A v1-attested device is **not wrappable**.

Any failure: the entry is discarded, the peer is treated as absent,
and the failure is surfaced. It is never downgraded to a warning and
never retried against a relaxed check.

### Size, capping, and old peers

A fully populated entry is ~320 bytes on the wire (36-byte device id
+ 32 + 32 + 64 + 8 + ~144 attestation + protobuf framing). 100
devices is ~32 KB, against 64 KiB payload guidance and the 1 MiB
envelope ceiling — **size is ruled out as a consideration.** The hub
**SHOULD** cap the whole-roster form so `RRoster` stays inside the
session's negotiated `max_envelope_size`; **256 entries** is the
recommended cap and is where `truncated` comes from.

Backward behaviour needs no negotiation. A client speaking to a hub
that predates this receives `RError(code=UNKNOWN_MESSAGE_TYPE)` on
its tag — a clean, terminal, one-T-one-R failure it can act on. A
hub speaking to an old client simply never receives a `TRoster`.
There is no capability flag, no feature negotiation, and no
`RVersion` change.

### Why not somewhere else

The alternatives were considered and rejected; the reasoning is in
`encryption.md` §5.4.6 and is summarised here because it is the
question a reader asks first.

- **Extending `presence_digest`** is a category error.
  `DevicePresence` is volatile and TTL-backed; the roster is
  permanent. Merging them forces a join between two lifetimes on
  every presence event and re-ships every device's key material on
  every presence *flap*. Worse, it turns a presence bug into a
  key-distribution bug, in a record that arrives unsolicited where a
  client has no natural place to hang verification.
  **`DevicePresence` and `DPresence` are unchanged by this.**
- **A new field on `RHello`** is a one-shot at the wrong moment.
  `RHello` fires once, at connect; a device that pairs *after* your
  `RHello` is invisible until you reconnect — and the minute after a
  device pairs is exactly when its key is needed.
- **A roster topic with retained messages** only works if
  subscribing yields current *state* rather than *history*, and the
  topic model has no retained-message semantic. Adding one is a
  change to every topic in the protocol.
- **A payload request answered by the hub** would make the hub a
  payload interpreter, creating a second class of "payloads the hub
  does read" — and that class grows. The general rule, which this
  section establishes: **the hub answers in the envelope; devices
  answer in the payload.** If the responder is the fabric itself,
  the request is a T with an R. If the responder is another
  household device, it is a payload on a topic. The seam is the
  responder, not the convenience.
- **An HTTP endpoint** would be a second protocol, a second auth
  path, a second thing to version, and a self-host parity hazard by
  construction.

### Self-host

`TRoster` is answered by whatever hub the household is connected to.
A self-hosted hub answers it identically out of its own storage,
with no call to anything Lockamy operates, and verification is
entirely local against the household authority root. Key
distribution does not depend on any particular hub being reachable,
and a self-hosted household gets bit-identical security properties.

---

## Error responses

Any T-message may be answered with `RError` instead of its matching
R-message. The tag echoes the request's tag.

```protobuf
message RError {
  // Stable error code. Add new codes by appending; never reuse a
  // retired code's number.
  ErrorCode code = 1;

  // Human-readable description. Not for programmatic use; intended
  // for logs and developer debugging.
  string message = 2;

  // Optional structured details. Schema varies by code.
  bytes details = 3;
}

enum ErrorCode {
  ERROR_UNKNOWN              = 0;

  // Session lifecycle
  VERSION_INCOMPATIBLE       = 1;
  AUTH_INVALID               = 2;
  AUTH_EXPIRED               = 3;
  HELLO_REQUIRED             = 4;  // T-message sent before THello
  ALREADY_HELLOED            = 5;  // Second THello in the same session

  // Protocol
  TAG_IN_USE                 = 10;
  MALFORMED_ENVELOPE         = 11;
  UNKNOWN_MESSAGE_TYPE       = 12;
  ENVELOPE_TOO_LARGE         = 13;

  // Topics
  TOPIC_INVALID              = 20;
  TOPIC_UNAUTHORIZED         = 21;
  SUBSCRIPTION_NOT_FOUND     = 22;
  PUBLISH_RATE_LIMITED       = 23;
  SUBSCRIBE_RATE_LIMITED     = 24;
  RETENTION_KEY_INVALID      = 25;
  RETENTION_KEY_LIMIT_EXCEEDED = 26;

  // Catch-up
  CATCHUP_HORIZON_EXCEEDED   = 30;
  CATCHUP_CURSOR_INVALID     = 31; // after_message_id is neither empty nor a canonical ULID

  // Pairing
  PAIR_SESSION_NOT_FOUND     = 40;
  PAIR_SESSION_EXPIRED       = 41;
  PAIR_SIGNATURE_INVALID     = 42;

  // Roster
  ROSTER_RATE_LIMITED        = 50;

  // Generic
  INTERNAL                   = 90;  // Hub-side bug; report to ops
  TEMPORARILY_UNAVAILABLE    = 91;  // Backoff and retry
  ABUSE_DETECTED             = 92;  // Suspicious pattern; session closing

  reserved 51 to 59;                // held for the roster family
}
```

`RError` never replaces a D-message. D-messages are unsolicited;
errors flow only in response to T-messages.

The roster family deliberately has **no** `ROSTER_DEVICE_NOT_FOUND`.
A requested device id the hub cannot answer for is simply **absent**
from `RRoster.entries`; a partial answer is a normal success and
never fails the request. `ROSTER_RATE_LIMITED` is the only roster
code in v1, and 51–59 are reserved beside it.

---

## Rate limits and abuse

v1 enforces per-session and per-account limits. Hitting a limit
returns `RError(code=PUBLISH_RATE_LIMITED)` or
`RError(code=SUBSCRIBE_RATE_LIMITED)`; suspicious patterns return
`RError(code=ABUSE_DETECTED)` and close the session.

Initial v1 limits (subject to public-beta tuning):

| Limit | Value | Scope |
|---|---|---|
| TPublish | 10/sec, 600/hour | Per session |
| TPublish | 50/sec, 6000/hour | Per account (all devices) |
| TSubscribe | 50 active | Per session |
| TSubscribe | 200 active | Per account |
| Payload size | 64 KiB | Per TPublish (larger payloads go out-of-band via WebRTC or Bitchain, v1.5+) |
| Carrier-session rate | 5/minute | Per account from new IPs, counted at `THello`; admission before authentication is per source address (below) |
| Pair sessions | 3 concurrent | Per account |
| TRoster | not yet set | Per session and per account |

Subject to rule 3 (which requires closing above the 1 MiB hard ceiling
without decoding and permits closing above a lower negotiated
`max_envelope_size`), a hub MUST answer `RError(code=ENVELOPE_TOO_LARGE)`
on its tag, without publishing, to a `TPublish` whose envelope exceeds
96 KiB, even when the session's negotiated `max_envelope_size` is
larger. The 64 KiB payload limit alone does not bound what a subscriber
receives, because `topic` and `payload_type` are copied into the
`DDeliver`. Without this bound, one publish could produce a delivery that
no subscriber can accept and that every catch-up replays for the
retention period.

Every limit is scoped to a session or an account, never to a carrier
artifact. The carrier-session-rate limit counts new **carrier
sessions**: on the WSS binding, WebSocket upgrades that complete,
including an RFC 8441 or RFC 9220 extended `CONNECT` that completes.
It never counts individual HTTP requests on any carrier. The
per-account count is applied at `THello`, when the session's account
becomes known; before that, admission is limited per source address
(below). The "new IP"
it refers to is the source address the carrier session was
established from, as seen by the hub's trusted edge. No limit is
keyed on the source address of an individual request within a
session.

These per-account limits do not restrict admission control before
authentication. A hub SHOULD also limit carrier-session establishment
and unauthenticated sessions per source address. The source address
is the one reported by a configured trusted proxy (for example, the
client-address header a CDN sets, where the origin accepts traffic
only from that CDN). A hub MUST NOT take a forwarded-address header
from any peer that is not a configured trusted proxy.

In the schema's `RateLimitDetails.scope` (carried in `RError.details`
as `ErrorDetails.rate_limit`), `RATE_LIMIT_SCOPE_CONNECTION` (value 1)
denotes the per-session limiter. The name predates the carrier-neutral
definition of a session; its numeric value and wire encoding are
unchanged.

`ROSTER_RATE_LIMITED` exists as a code so the limit can be turned on
without a wire change; the **numbers** are a public-beta abuse-policy
decision and are deliberately not fixed here. Note when setting them
that fetch-before-wrap makes one `TRoster` per device admitted an
expected, human-paced event, not a hot path — a limit tuned as though
it were a hot path would break the normal flow.

Abuse heuristics live server-side and look only at metadata
(message frequency, recipient graph, session patterns). The hub
**does not** inspect payload contents, in keeping with the E2E
stance. See `agents/projects/quickring.md` for the locked rationale.

---

## Versioning

- Major version is part of the `TVersion` string (`quickring.v1`,
  `quickring.v2`, etc.), which is the only version authority. It is
  mirrored in each carrier binding's identifiers: on the WSS binding,
  the subprotocol string and the endpoint path (`/v1`, `/v2`). These
  name the binding. They do not negotiate (see "Carriers").
- Within a major version, the protocol is backward-compatible.
  New message types are additive; new fields on existing messages
  must be optional.
- A carrier binding that this standard adds is additive. It gets new
  endpoint paths under the same major version, satisfies every rule
  of the carrier contract, carries the same envelope, and negotiates
  with the same `TVersion`. It changes no envelope byte and needs no
  major bump. Implementations do not add bindings (see "Carriers").
- Breaking changes require a major version bump. The hub supports
  the previous major version for at least **90 days** after a new
  major version goes live, to give SDKs and third-party agents
  time to migrate.
- This v1 spec is pre-public-beta. Until v1.0.0 ships publicly,
  the protocol may break without notice. Once public beta opens,
  all changes follow the rules above.
- **Public beta** begins with the first revision of this specification
  tagged `v1.0.0-beta.1` (or any later `v1.0.0-beta.*` or `v1.0.0` tag)
  in this repository. The repository announces it in that tag's release
  notes. A hub or client release is "from public beta on" when it claims
  conformance to that revision or a later one. The two MUSTs that public
  beta gates (the hub's hard end for the unlabeled hello format, and the
  client's refusal of format 0) are tested against that claim.

---

## What's deliberately not in v1

These are planned for later phases per the project roadmap. They
do not appear in this version of the protocol.

- **File transfer** (`v1.5`). Two complementary mechanisms, both
  keep file bytes off the hub:
  1. **P2P via WebRTC** — for ad-hoc transfers between two online
     agents. The hub carries signaling envelopes via the existing
     publish/subscribe mechanism (`payload_type = "signal"`) but
     never the file bytes.
  2. **Bitchain manifest references** — for content-addressed
     transfers, especially when the sender may go offline before
     the receiver picks up, or when the same content is fanned out
     to many devices. A `TPublish` carries `payload_type =
     "bitchain_ref"` and a payload containing the manifest URI
     (`bitchain://manifest/<hash>`). The receiving agent resolves
     the manifest via Bitchain's own retrieval path (local cache,
     S3, a Refraction instance, or peer Quickring agents acting as
     Bitchain stores). The hub sees only the reference, never the
     blocks. Natural fit for firmware drops to Thunderhead boxes,
     shared media collections, and any content the user already
     has in their Bitchain store.

  Choice between the two is an application-layer decision: WebRTC
  for interactive "send this now" flows, Bitchain refs for
  durable / fanout / store-and-forward shapes. The wire protocol
  treats both uniformly as opaque payloads with a type hint.
- **`DRosterChanged`** — a push notifying a device that the account
  roster changed. **Envelope field 106 is reserved for it and it is
  deliberately not defined in v1.** It would buy freshness that a
  hostile hub cannot be forced to provide, and against a cooperative
  hub the fetch-before-wrap rule already covers every case that
  matters — so building it now would be a third envelope variant
  delivering a property the design does not rest on. The reservation
  keeps the addition additive and unhurried if publish-cadence data
  ever justifies it.
- **A `roster_version` / `roster_digest` cache hint on `RHello`.**
  Rejected as premature rather than wrong. Its only consumer is a
  cache heuristic, a hostile hub can lie about it freely, and adding
  a field to the one message every implementation must parse
  forever, to save an occasional small round trip, is the wrong
  trade today. It is an additive field later if real telemetry
  justifies it.
- **Roster freshness proofs / key transparency.** The hub can
  withhold or stale a roster entry, and v1 accepts that as a named
  residual (see "Roster read"). Forcing a directory to *prove*
  freshness is the key-transparency problem and is not attempted
  here.
- **Additional carriers.** v1 defines one carrier, the WSS binding,
  and no other carrier conforms. Further carriers (for example, an
  HTTP streaming carrier for networks that refuse the WebSocket
  upgrade) are additive under "Carriers" and "Versioning": the same
  envelope, and no change to message ordering, authentication or E2E.
  Their carrier-level rules (upstream ordering across requests,
  acknowledgement, and a carrier session credential binding each
  request to its session under rule 7) are not defined in v1 and need
  a security design before use. Mapping Quickring semantics onto REST
  resources (topics in URLs, delivery by webhook) is not a carrier and
  is rejected: it would be a second wire contract.
- **Teams / multi-account topics** (`v2.5`). The `team/` topic
  prefix is reserved but unused.
- **Federation** (`v3+`). v1 is hub-anchored. No `@user@otherhub`
  identity, no inter-hub message routing.
- **Client-to-client history sync.** A device holding older history
  of a topic sends it, sealed, to another device that may read that
  topic. The hub would only relay it. Not specified in this revision:
  no message, path or payload is defined for it yet.
- **Server-side search, moderation, or content inspection**. Out
  of scope at the protocol level; locked decision in the project
  brief.

---

## Open questions

Captured for resolution before v0 implementation begins.

**Resolved during the Developer review (kept here for the record):**

- ~~**Auth methods in `THello`.**~~ **Resolved:** `THello.auth` is
  a `oneof`, reserved from day one so additional methods are
  additive later, but v1 implements only the `bearer_token` arm.
  Gets the wire-compatibility safety without the v1 scope.
- ~~**Binding `device_id` to a proven device key at connect.**~~
  **Resolved (additive):** `device_id` was self-asserted at `THello`
  — any holder of an account token could claim any `device_id` on the
  account. `RVersion` now carries a server-issued `hello_challenge`
  and `THello` carries a standalone `device_key_signature` (field 6);
  when present, the hub verifies an Ed25519 signature over
  `(hello_challenge ‖ account_id ‖ device_id)` against the device's
  registered key and rejects `AUTH_INVALID` on mismatch. It is a
  *binding* on top of token auth, not a replacement, and a *standalone
  field rather than a oneof arm* so it coexists with `bearer_token`
  today and can stand alone later (tokenless proof-of-possession, once
  the hub can resolve an account from a key) without a wire break.
  This is the ordered prerequisite for any per-device authorization
  that trusts `sender_device_id`. **Amended (2026-12-23, additive):**
  the signed message gains a context string, length prefixes and the
  hub's authority (`qr-hello-pop-v1`, see "Proof-of-possession
  message"), selected by `RVersion.hello_pop_format` (field 5). In both
  formats each id consists entirely of 1 to 128 bytes, each byte in
  `[A-Za-z0-9-]`. The unlabeled message is verified beside it only
  until an operator-configured hard end, in effect by default from
  public beta, and client releases from public beta on never sign it.
- ~~**Exposing the hub build over the wire.**~~ **Resolved (additive,
  2026-08-20):** `RVersion` now carries `server_version` (field 4), the
  hub's own build string, for diagnostic surfaces (Courier's
  Version/Diagnostics screen). It rides the existing handshake with no
  new envelope variant and no extra round trip — the server-side
  counterpart to the client's `ClientInfo`. Ruled diagnostic-only:
  `version` (field 1) alone governs negotiation, clients MUST NOT branch
  on `server_version`, it is unauthenticated, and it is empty-tolerant
  (rendered "unknown", never malformed). Chosen over a dedicated
  diagnostic message on protocol-minimalism grounds — a single
  informational string does not earn a new variant.
- ~~**`payload_type` enum vs. free-form string.**~~ **Resolved:**
  free-form string. `payload_type` is an application-layer hint the
  hub never interprets, and the value space is owned by apps, not
  the protocol — so locking it into the wire proto would force a
  protocol release every time an app invents a message kind. The
  Bitchain-ref addition is the proof case.
- ~~**Pairing: two responses to one tag.**~~ **Resolved:**
  `TPair(CLAIM)` now gets an immediate terminal `RPairClaimed`, and
  approval/rejection/timeout arrives as a separate `DPairResult`
  push. No tag ever receives two responses.

**Still open:**

1. **Should `TPublish` have a `delivery_receipt_requested` flag**
   that asks the hub to push a `DDelivered` (separate from
   `DDeliver`) when each recipient device acknowledges? Current
   draft: no, keep the protocol simple; receipts are an
   application-layer concern.
2. **Should `subscription_id`s be globally unique or
   per-session?** Current draft: per-session (server-assigned
   strings, opaque to client, scope = this session).
3. **Heartbeat cadence** — 30 seconds chosen somewhat arbitrarily.
   Should be load-tested before public beta to balance presence
   accuracy against hub CPU cost.
4. **`DPairResult` delivery when the new device is briefly
   disconnected.** The new device holds its session open while
   waiting for approval, so in the common case `DPairResult` pushes
   straight down it. But if that session ends between
   `RPairClaimed` and approval, the push has nowhere to go. Options:
   the new device polls a `TPair(step=POLL)` in a new session, or the
   pairing bootstrap session supports the normal resume
   mechanism. Not resolved in the schema: `PairStep` has no `POLL` step,
   and the reference hub implements pairing without one.

---

## References

- **9P protocol** (Plan 9 from Bell Labs) — the foundational
  influence. http://man.cat-v.org/plan_9/5/intro
- **XMPP** — wisdom borrowed without adopting the protocol:
  - XEP-0198 Stream Management (reconnect / resume / ack semantics)
  - XEP-0280 Message Carbons (multi-device fanout)
  - XEP-0313 MAM (offline catch-up shape)
  - XEP-0384 OMEMO (E2E key management; feeds the encryption.md spec)
- **Project brief:** `agents/projects/quickring.md` in
  `lockamy-studios/agents`. Locked decisions, mandate, phasing.
- **Bitchain:** content-addressed binary versioning. Manifest
  references travel as Quickring payloads; blocks resolve via
  Bitchain's own retrieval path. Repo: `dlockamy/bitchain`.
- **Lockamy Studios developer agent:** `agents/developer.md` —
  stack conventions, error-handling discipline.

---

## Appendix: conformance vectors

Each vector here was computed by a script, not by hand. An
implementation compares its own results with these.

### A. Mailbox names

The topic is `account/acct-1/mailbox/<name>`. "Bytes" is the length of
`<name>`.

| `<name>` | Bytes | Result |
|---|---|---|
| `quote.request` | 13 | valid |
| `site-1` | 6 | valid (and not the device `site-1`) |
| `a_b-c.0.z9` | 10 | valid |
| `a` × 64 | 64 | valid |
| `a` × 32, `.`, `b` × 31 | 64 | valid |
| `a` × 65 | 65 | `TOPIC_INVALID` |
| `a` × 32, `.`, `b` × 32 | 65 | `TOPIC_INVALID` |
| (empty) | 0 | `TOPIC_INVALID` |
| `a..b` | 4 | `TOPIC_INVALID` |
| `.a` | 2 | `TOPIC_INVALID` |
| `a.` | 2 | `TOPIC_INVALID` |
| `Quote` | 5 | `TOPIC_INVALID` (never case-folded) |
| `%41` | 3 | `TOPIC_INVALID` (never percent-decoded) |
| `a`, 0x00, `b` | 3 | `TOPIC_INVALID` |
| `é` (0xC3 0xA9) | 2 | `TOPIC_INVALID` |
| `*` | 1 | `TOPIC_INVALID` |
| `a.*` | 3 | `TOPIC_INVALID` |
| `a/b` | 3 | `TOPIC_INVALID` |

The topic `account/acct-1/channel/quote.request` is `TOPIC_INVALID`.

### B. Catch-up cursor

One topic holds four entries. They were written in the order m2, m0,
m3, m1, which is not the order of their ids, so that ties are seen to
sort by `message_id`:

| Entry | `server_time_ms` | `message_id` |
|---|---|---|
| m0 | 1000 | `01JFZ00000000000000000000A` |
| m1 | 1000 | `01JFZ00000000000000000000B` |
| m2 | 1000 | `01JFZ00000000000000000000C` |
| m3 | 1001 | `01JFZ00000000000000000000D` |

`…B` stands for `01JFZ00000000000000000000B`, and so on. "Absent"
means `after_message_id` is not set. `limit = 0` means the hub's own
page size, which is larger than 4 here. **Clock:** the hub's clock is
mocked at 1002 ms, so its safe watermark is `W = 1002`, and every
`since_ms` here is within the 7-day horizon. `CATCHUP_HORIZON_EXCEEDED`
never applies to these vectors.

| Request | Result |
|---|---|
| `since_ms = 999`, absent, `limit = 2` | m0, m1; `has_more` true; `cursor_applied` false |
| `since_ms = 1000`, absent | m3 only (the legacy cursor: m1 and m2 are behind it) |
| `(1000, "")` | m0, m1, m2, m3 (`""` includes the millisecond) |
| `(999, "")`, `limit = 2` | m0, m1; `has_more` true; `cursor_applied` true |
| `(1000, …B)`, `limit = 2` | m2, m3; `has_more` false |
| `(1000, …C)` | m3 |
| `(1000, …B)` after m1 is pruned | m2, m3 (no existence check) |
| `(1001, …D)` | nothing; `has_more` false |
| `(1000, "01jfz00000000000000000000b")`, lowercase | `CATCHUP_CURSOR_INVALID` |
| `(1000, "81JFZ00000000000000000000B")`, first character `8` | `CATCHUP_CURSOR_INVALID` |
| `(1000, "01JFZ0000000000000000000B")`, 25 characters | `CATCHUP_CURSOR_INVALID` |

**Check order.** Subscription `s-own` belongs to this session and is
still authorized. `s-revoked` belongs to this session, but its grant
was revoked. `s-foreign` belongs to another session, and `s-missing`
does not exist. Each request uses the invalid cursor id `abc`, so the
earliest failing check decides the result:

| `subscription_id` | Cursor | Result |
|---|---|---|
| `s-foreign` | `(999, "abc")` | `SUBSCRIPTION_NOT_FOUND` |
| `s-missing` | `(999, "abc")` | `SUBSCRIPTION_NOT_FOUND` |
| `s-revoked` | `(999, "abc")` | `TOPIC_UNAUTHORIZED` |
| `s-own` | `(999, "abc")` | `CATCHUP_CURSOR_INVALID` |
| `s-own` | `(999, "")` | success |

### C. Proof-of-possession messages

The inputs are:

- `hello_challenge`: the 32 bytes 0x00, 0x01, … 0x1f.
- `hub_authority`: `hub.example.com`. A client that sent the TLS server
  name `Hub.Example.COM.` uses this canonical form.
- `account_id`: `acct-1`.
- `device_id`: `device-0`.

The **labeled** message (format 1) is 83 bytes:

```text
71722d68656c6c6f2d706f702d763100
000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
000f 6875622e6578616d706c652e636f6d
0006 616363742d31
0008 6465766963652d30
```

The **unlabeled** message (format 0) is 46 bytes:

```text
000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
616363742d31
6465766963652d30
```

Signatures use the Ed25519 private key (seed) from RFC 8032 section
7.1, test 1:

- Seed: `9d61b19deffd5a60ba844af492ec2cc44449c5697b326919703bac031cae7f60`.
- Public key: `d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a`.

The signatures are:

- Over the labeled message:

  ```text
  8b5076919b7fd4c16bf701fae7478ca4d107f6f773cd7d4be9d2178e057ccf01
  5cd7837d6f2a126571085e9d2e4946b1325ebe170f427fd6eb43851f573fa20c
  ```

- Over the unlabeled message:

  ```text
  218b64e75d80992da05d220452bb62ae4f2ea6223658513804e17615d5899f74
  2d7e7829da6c5c836517c5772c2187a676493c1453d5a1dabec6013a6982930a
  ```

Ed25519 is deterministic, so every correct implementation produces
these exact bytes. With the same key, the empty message gives RFC 8032's
own test-1 signature. Check that first.

### D. Hello decisions

**Hub.** The hub selects format 1, with the inputs of C. Unless a row
says otherwise, the registered key for `device-0` is the test-1 public
key above, and the unlabeled format is still accepted (its hard end has
not been reached). "Labeled signature" and "unlabeled signature" are the
two signatures above. "Proven" means the device has already proved the
labeled format to this hub.

| Device state | `device_key_signature` | Result |
|---|---|---|
| Not proven | Unlabeled | Accepted; still not proven |
| Not proven | Labeled | Accepted; now proven |
| Proven | Labeled | Accepted |
| Proven | Unlabeled | `AUTH_INVALID` (downgrade) |
| Proven | None | `AUTH_INVALID` (downgrade) |
| Proven | Labeled signature with its first byte changed from 0x8b to 0x8a | `AUTH_INVALID` |
| Not proven, hard end reached | Unlabeled | `AUTH_INVALID` |
| Not proven | None | Accepted, bearer-only |
| Registered key is RFC 8032 test-2's public key | Labeled | `AUTH_INVALID` |
| No registered key, never revoked | None | Accepted, bearer-only (unproven) |
| Registration revoked | None | `AUTH_INVALID` |
| Any, with `device_id` = `dev a` | Labeled | `AUTH_INVALID`, before any signature is verified |

**Client** holding a registered device key:

| `RVersion` | Client release | Result |
|---|---|---|
| Format 2 (unknown), 32-byte challenge | Any | Fails the hello; signs nothing |
| Format 0, 32-byte challenge | Before public beta | Signs the unlabeled format |
| Format 0, 32-byte challenge | From public beta on | Fails the hello; no bearer-only fallback |
| Format 1, 32-byte challenge | Any | Signs the labeled format |
| Format 1, 16-byte challenge | Any | Fails the hello |
| Format 1, empty challenge | Before public beta | Sends `THello` without a signature (nothing to sign); the hub's downgrade rules then decide |
| Format 1, empty challenge | From public beta on | Fails the hello |

---

*Last updated: 2026-11-11 (v0 shipped 2026-06-06, tag `v0`). Maintained by the
Messaging Architect agent. Developer review pass complete; the canonical
`.proto` is published at `../proto/quickring/v1/quickring.proto` and the v0
subset is implemented end to end (hub QR-3..6, Fabric Kit QR-7, agent
QR-8/9 — epic QR-1 closed). Ownership reframed per ADR-0002: this standard
owns both layers; message-kit and Fabric Kit are conforming implementations.
2026-11-11: made carrier-neutral, with no envelope change and no field
change. A session is now defined per carrier session, not per WebSocket
connection, and tag tracking, heartbeats and rate limits are scoped to the
session. Added the "Carriers" section (carrier contract, stream framing,
WSS binding). On the WSS binding the `quickring.v1` subprotocol offer and
echo are now normative: a change to the upgrade handshake, not to the
envelope. Carrier keepalives no longer count toward liveness, and the hub
re-validates a session's registration on its own clock, so a revoked
session closes within 30 seconds plus the time one check takes to
complete, or 60 seconds while checks cannot complete. Carrier contract
rule 7 binds every envelope of a session to one peer. A hub closes a
carrier session that has not reached `RHello` or pairing wait within
10 seconds. A receiver closes the session on a text message or a
zero-length binary message, and a stream carrier closes on a `len32`
of 0. On the WSS binding every frame and every reassembled message is
bounded at 1 MiB from upgrade completion. A forwarded client address is
taken only from a configured trusted proxy. A `TVersion.max_envelope_size`
of 0 states no preference, a server never fixes a negotiated value below
128 KiB, the negotiated value applies in both directions, and a hub
rejects a `TPublish` envelope over 96 KiB. "Connection rate" is renamed
"Carrier-session rate". `TVersion` remains the only version authority.*
