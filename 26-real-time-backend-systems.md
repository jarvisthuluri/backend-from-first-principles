# Real Time Updates in Backend Systems

*Post 26 of 31 · [Series index](README.md)*

The bookstore has accepted an order. The customer now wants to know whether it has shipped. Refreshing the page every few seconds works, although it gives the customer a minor administrative role in our fulfillment system.

Real-time features deliver changes within a latency target that suits the product. Order tracking might tolerate seconds. Collaborative editing may require a much tighter target. The design includes transport, durable state, access control, delivery behavior, and recovery when a connection inevitably disappears.

## Define what the customer needs to observe

Our order page needs the current fulfillment status and timely updates when it changes. The customer submits commands such as cancellation through the existing authenticated HTTP API. The update stream tells the page about committed outcomes.

| Product requirement | Design consequence |
| --- | --- |
| Show current order status on opening the page | Load an authoritative snapshot |
| Reflect a status change within a few seconds | Choose and measure an update delivery path |
| Recover after a laptop sleeps | Reconnect and reconcile missed changes |
| Protect purchase history | Authorize the specific order subscription |
| Remain correct after duplicate delivery | Include stable event identity and resource version |

Decide whether the interface needs every intermediate event or only the latest state. A status display can often resynchronize from a snapshot. A customer-visible activity history needs retained events or another durable history model.

## Compare the delivery mechanisms

| Mechanism | Interaction | Suitable bookstore use | Main operational consideration |
| --- | --- | --- | --- |
| Periodic polling | Client requests the latest state at intervals | Infrequent order changes | Request volume and detection delay |
| Long polling | Server holds a request until a change or timeout | Updates over a request-response interface | Timeout and reconnect behavior |
| Server-Sent Events | Server sends text events through an HTTP response | Order status or export progress | Streaming support and recovery cursor |
| WebSocket | Persistent bidirectional messages | Interactive support or collaborative work | Message protocol and connection lifecycle |

With 10,000 active pages polling every five seconds, evenly spread polling generates roughly 2,000 requests per second before retries and other page activity. This illustrative calculation helps compare a polling budget with the cost of maintaining streams. Randomizing polling timing can reduce synchronized bursts.

Conditional GET requests can use validators such as ETags to avoid retransmitting an unchanged representation. The server still receives and evaluates the request. Choose cache behavior deliberately for private order data. [HTTP conditional requests](https://www.rfc-editor.org/rfc/rfc9110.html#section-13)

## Use a server event stream for order updates

Server-Sent Events use the `text/event-stream` format. A browser's `EventSource` consumes the stream, dispatches events, and supports reconnection behavior. Our illustrative event carries a versioned order update. [HTML Server-Sent Events standard](https://html.spec.whatwg.org/multipage/server-sent-events.html)

```text
id: evt_1042_18
event: order.updated
data: {"orderId":"order_1042","version":18,"status":"shipped"}

```

The blank line terminates the event. The event ID identifies a delivery position under our contract, while the order version identifies the state of this particular resource. Those identifiers serve different purposes.

Native `EventSource` provides a URL and a credentials option, with no general constructor option for arbitrary request headers. A same-origin cookie session can fit the browser integration, subject to the application's session protections. A fetch-based streaming client needs its own parsing, retry, and recovery behavior. [Browser EventSource interface](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)

For the bookstore's initial feature, ordinary HTTP commands plus an authorized server event stream provide the interaction the order page needs.

## Know when bidirectional messaging earns its complexity

WebSocket establishes a connection through an opening handshake and exchanges framed messages in both directions. RFC 6455 defines control frames including Ping, Pong, and Close. The application still defines the meaning of its messages, acknowledgments, and recovery. [WebSocket protocol](https://www.rfc-editor.org/rfc/rfc6455.html)

A support conversation might need message IDs, conversation membership, accepted-message acknowledgments, history retrieval, and reconnect behavior. A successful socket write establishes a different milestone from the recipient displaying a message.

Validate the schema and size of each message. If commands travel through a socket, retain their authorization, business rules, transaction boundaries, and idempotency semantics. Changing transport leaves those responsibilities with the application.

## Publish committed changes through a durable path

Order status changes must commit before they are presented as accepted outcomes. The outbox pattern from earlier posts records the state change and its event in the same database transaction. A publisher then delivers committed events to the update system, with duplicate handling where publication is retried. [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

```mermaid
flowchart LR
    T[Order transaction] --> D[(Order and outbox)]
    D --> P[Event publisher]
    P --> E[Event distribution]
    E --> A[Gateway instance A]
    E --> B[Gateway instance B]
    A --> C[Authorized customer connections]
    B --> F[Authorized customer connections]
    H[Retained history or snapshot API] --> A
    H --> B
```

Several gateway instances can each own active client connections. Event distribution must reach the instances holding the relevant subscriptions. A competing-consumer work queue may deliver an event to one worker, which has different semantics from broadcasting it to every interested gateway.

Redis Pub/Sub offers at-most-once delivery, so a disconnected subscriber can miss a publication. Use it only within a recovery design that tolerates those gaps. A retained stream can provide history, but its retention, acknowledgment, persistence, and consumer configuration need explicit choices. [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/), [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)

## Close the snapshot and subscription gap

A page can miss a change if it fetches a snapshot, the order changes, and only then it subscribes. Reversing those actions without coordination can introduce another race.

One design reads a consistent snapshot together with a compatible stream cursor, then replays events after that cursor before continuing with live delivery. Another subscribes first, buffers bounded events, fetches a versioned snapshot, and applies only compatible later versions. Both require a defined handoff so replay and live delivery overlap safely.

For our order, the client can ignore an update at or below its current version. If it sees a version gap and the contract requires consecutive versions, it resynchronizes. If the snapshot already reflects a later version, older buffered updates must not move the display backward.

A latest-state notification could instead tell the client to refetch the resource. That reduces the amount of domain state carried by events, while adding read traffic. Choose according to update frequency and the required history.

## Reconnect with a defined recovery contract

SSE can carry event IDs and send `Last-Event-ID` on reconnection. The application has to retain and interpret the corresponding history. An event ID alone cannot reconstruct an event the server no longer stores. [SSE reconnection and event IDs](https://html.spec.whatwg.org/multipage/server-sent-events.html#the-last-event-id-header)

Treat a cursor as scoped to an authorized stream. Validate it, bound replay work, and define behavior when it is invalid or older than retention. Our proposed contract can require a fresh snapshot after retention expires, then establish a new compatible cursor.

Reconnect with bounded backoff and jitter after failures. A rolling deployment can disconnect many clients together, and immediate retries from every browser can turn a routine restart into an unplanned load test.

## Bound connection and delivery resources

Each connection consumes some combination of sockets, memory, buffers, and gateway capacity. Count active connections, queued bytes, event rate, and delivery lag. Size limits for ordinary HTTP requests do not automatically protect a persistent stream.

A slow consumer can accumulate pending data. Bound its queue and choose a policy such as coalescing replaceable state updates, requesting resynchronization, or disconnecting the client. Coalescing must preserve the application's required event history.

The classic browser WebSocket API lacks built-in backpressure for received messages. The application needs limits and processing policies to prevent an arriving stream from consuming excessive memory or CPU. [Browser WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)

Configure proxies and servers for streaming, flushing, and idle timeouts. Heartbeats can help detect dead connections and keep an otherwise healthy idle path active where infrastructure permits it. A heartbeat confirms a transport observation, while order delivery still follows the event contract.

## Authorize the connection throughout its lifecycle

Authenticate connection establishment and authorize each requested subscription or command. Check allowed browser origins where applicable, use protected transport, and define what happens when sessions expire or permissions change. Keep bearer credentials out of query strings and logs where possible, since URLs travel through many diagnostic systems. [OWASP WebSocket security](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html)

An order subscription should expose only the fields its viewer may see. Administrative streams, customer streams, and tenant boundaries need explicit policies even when they share the same gateway implementation.

During shutdown, stop new admission, drain according to the bounded lifecycle from Post 21, and allow clients to reconnect to another instance. Durable state and replay support make that transition recoverable.

## Exercise interrupted delivery

- Change an order between snapshot retrieval and live subscription.
- Deliver duplicate and delayed versions and verify the display never regresses.
- Disconnect during an update and recover through replay or resynchronization.
- Reconnect after retention expires and follow the documented reset path.
- Expire a session or revoke access while the connection remains open.
- Slow a consumer and verify bounded memory and the overflow policy.
- Restart a gateway with many active clients and measure recovery load.

Track commit-to-delivery latency separately from connection uptime. A connected page with stale order information is still failing the feature the customer came to use.

## Series connection

This article develops the real-time systems topic from the series' original roadmap using the protocol specifications linked above. Its bookstore design builds on request context, queues, authorization, graceful shutdown, and capacity planning from the preceding posts. [Backend from First Principles roadmap](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)

[Previous — Object Storage and Large Files](25-object-storage-and-large-files.md) · [Series index](README.md) · [Next — Testing and Code Quality](27-testing-and-code-quality.md)
