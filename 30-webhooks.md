# Webhooks and Reliable Event Delivery

*Post 30 of 31 · [Series index](README.md)*

The bookstore has accepted an order. The customer has paid, closed the browser, and returned to more pressing matters. Our backend would still like to know whether the payment succeeded. Asking the browser to deliver this news would give a closing tab rather more responsibility than it deserves.

A webhook lets another service notify our backend when something happens. The interesting engineering begins when the notification arrives twice, arrives late, or fails to arrive at all. This post follows a payment event into the bookstore and examines the decisions that make receiving it reliable.

## An event delivered through HTTP

A webhook subscription tells a producer where to send notifications for selected events. When a matching event occurs, the producer sends an HTTP request to the configured receiver. Polling instead asks for updates repeatedly. Neither mechanism removes the need to handle failures. [GitHub's introduction to webhooks](https://docs.github.com/en/webhooks/about-webhooks)

For the bookstore, the payment provider is the producer. Our `POST /webhooks/payments` endpoint is the receiver. The customer-facing order API remains separate: it lets the frontend read the order's current state while payment confirmation happens asynchronously.

A webhook is also distinct from the browser's live connection covered in [real-time systems](26-real-time-backend-systems.md). Receiving a payment notification can trigger a status update that the browser later sees through polling, server-sent events, or a WebSocket.

## Identify the event and the business object

Here is a fictional provider's event envelope. Its field names are illustrative, not a Stripe or GitHub payload:

```json
{
  "id": "evt_204",
  "type": "payment.succeeded",
  "schema_version": "1",
  "account_id": "merchant_bookstore",
  "data": {
    "payment_id": "pay_781",
    "order_id": "ord_42",
    "amount_minor": 2400,
    "currency": "USD"
  }
}
```

The event ID identifies a notification. The payment ID identifies a payment. The order ID identifies our business record. Those identities are related but not interchangeable: several events can describe one payment, and one order may have several payment attempts.

Before marking this order paid, our proposed bookstore handler checks the expected merchant account, the stored payment-to-order association, currency, and amount. A signed event can be genuine while referring to a different account or payment attempt. Authorization and business validation remain necessary after authentication.

## Authenticate the delivery before acting

Use the producer's documented verification method. GitHub, for example, signs deliveries using a configured secret and provides an HMAC-SHA256 signature header. Its guidance calls for validating the payload and using a timing-safe comparison. Keep the secret outside source control. [Validating GitHub webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)

For our receiver, verification belongs before any business side effect. Preserve the exact request body bytes needed by the provider's verifier; parsing JSON and serializing it again can change those bytes. Use the official verification library when available. If the provider signs a timestamp, apply its freshness rules as well as verifying the signature. Timestamp checks and event deduplication address different problems.

Stripe documents signature verification, duplicate events, delivery ordering limitations, and retries for its own event system. These are provider-specific semantics to read before implementing an integration, rather than assumptions shared by all webhooks. [Stripe webhook integration guide](https://docs.stripe.com/webhooks)

Keep HTTPS enabled, limit request sizes, and subscribe only to events the service needs. GitHub also recommends prompt responses and asynchronous processing for longer work. The exact response deadline depends on the producer. [GitHub webhook best practices](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)

## Acknowledge durable acceptance

For this bookstore, a successful HTTP acknowledgment means the verified event has been durably accepted for processing. It does not mean a receipt has already been emailed.

```mermaid
sequenceDiagram
    participant P as Payment provider
    participant H as Webhook endpoint
    participant D as Durable inbox
    participant W as Worker
    P->>H: Deliver signed event
    H->>H: Verify signature and validate envelope
    H->>D: Commit event with unique identity
    D-->>H: Stored or already accepted
    H-->>P: Success acknowledgment
    W->>D: Claim pending event
    W->>W: Apply guarded order transition
    W->>D: Commit outcome and outgoing work
```

A database inbox is one possible implementation. A worker claims pending rows with a lease or database locking so crashed work can be recovered. Another design can use a durable queue, provided acknowledgment follows a confirmed durable enqueue and duplicate handling remains correct.

The dangerous version is returning success and then starting an in-memory task. A process restart between those actions can lose the event after the producer believes delivery succeeded. We met the same durability boundary in [task queues and transactional email](16-task-queues-and-transactional-email.md).

## Duplicate delivery must be harmless

Imagine the inbox commit succeeds, but our acknowledgment gets lost. If the producer retries, the receiver sees an event it already accepted. That is a normal ambiguity at a network boundary.

Our design gives the inbox a database-enforced unique key containing the provider, account scope, and event ID. This makes concurrent duplicate deliveries compete at one durable boundary. A separate lookup followed by an unprotected insert would leave a race.

```text
Receive verified event
  Insert inbox record under its unique identity
  If it already exists, retain the original processing state
  Commit before acknowledging acceptance
```

An existing pending event still needs processing. An existing failed event needs the established recovery path. A duplicate request should not reset either record to "completed" just to make the dashboard look reassuring.

Event deduplication alone also does not guarantee a single business effect. Separate event IDs might describe the same successful payment. Our order update therefore requires the expected payment identity and a permitted transition from unpaid to paid. A database constraint can also prevent a second receipt job for the same payment.

Keep deduplication records long enough for the integration's documented replay and recovery needs. Deleting them creates a new window in which an old notification may look new.

## Protect side effects across worker crashes

Suppose a worker marks the order paid, sends a receipt, then crashes before recording completion. Retrying the whole handler could send another receipt.

For the bookstore, commit the order transition, inbox outcome, and receipt outbox record in one database transaction. A separate sender delivers the outbox work. The sender still needs safe retry behavior: use a downstream idempotency mechanism where available and a stable operation identity. A local transaction cannot atomically commit a remote email provider's action.

This is the same principle from [business logic](14-business-logic.md): locate each consistency boundary explicitly. "Exactly once" written in a comment does not widen a database transaction to include the internet.

## Handle late and out-of-order events

Our proposed order state machine should reject an old notification that would turn a paid order back into pending. A refund is a distinct supported transition, not a reason to overwrite the record with whichever payload arrived last.

When a notification is insufficient to determine the current state, fetch the authoritative resource through the producer's authenticated API if the integration supports that pattern. Bind the lookup to the expected account and resource. Do not fetch arbitrary URLs embedded in an event.

A reconciliation job can compare unresolved local payments with the provider's records. This covers gaps beyond routine webhook processing, including prolonged outages and exhausted retries. Recovery is part of the integration, not evidence that the webhook has failed as a concept.

## Define retries and recovery explicitly

Do not assume every producer automatically retries. GitHub documents that failed deliveries require manual redelivery or an automated recovery process you arrange. [Handling failed GitHub deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries)

For our receiver, temporary storage failure should not receive a success acknowledgment. Once an event is durably accepted, our worker retry policy owns internal processing failures. Use bounded attempts, backoff, and a reviewable failure state rather than an endless tight loop.

Distinguish malformed or unauthenticated requests from temporary outages. Document how unsupported event types are handled. An authenticated event we intentionally ignore can be acknowledged according to the provider's contract; it should not accidentally enter the order-update path.

## Sending bookstore webhooks introduces another boundary

If partners subscribe to `order.shipped`, the bookstore becomes the producer. Design stable event IDs, payload versions, per-subscriber delivery records, signing, retry schedules, and replay controls. Reuse an event ID across retries while tracking each delivery attempt separately.

Customer-supplied destination URLs also create an SSRF risk: our delivery service might be induced to call internal services or cloud metadata endpoints. Validate destinations, restrict outbound network access, account for DNS resolution changes, and reject or revalidate redirects. URL string checks alone are insufficient. [OWASP SSRF prevention guidance](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)

## Test the failure paths

For this bookstore, useful integration checks include:

- Reject a changed body with an invalid signature before storing payment work.
- Deliver the same event concurrently and verify a single inbox identity.
- Crash after acceptance and verify pending work resumes.
- Retry a worker after its transaction commits and verify no second order transition.
- Deliver an older event after a newer one and verify the allowed state remains intact.
- Simulate storage failure and verify the receiver does not acknowledge durable acceptance.
- Replay a failed event through an authorized recovery action with an audit trail.

Monitor acceptance latency, oldest pending event age, processing failures, duplicate counts, and reconciliation discrepancies. Log event and payment identifiers with appropriate access controls; avoid dumping full customer payloads or signing secrets into logs. The [observability post](20-logging-monitoring-and-observability.md) explains why processing outcomes need visibility beyond HTTP status codes.

The bookstore can now receive news from another service without assuming the network delivers it politely. The payment confirmation may arrive late. It should still arrive somewhere prepared.

## Series connection

This article develops the Webhooks topic from the series roadmap using provider documentation and the bookstore's earlier work on authentication, transactions, jobs, and observability. [Backend from First Principles roadmap](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)

[Previous — OpenAPI](29-openapi.md) · [Series index](README.md) · [Next — DevOps for backend engineers](31-devops-for-backend-engineers.md)

