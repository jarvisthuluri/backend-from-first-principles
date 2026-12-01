# Logging Monitoring and Observability for Backend Services

*Post 20 of 31 · [Series index](README.md)*

The bookstore is slow. CPU usage looks comfortable, the servers are running, and a customer has sent the considerably more precise report that checkout has been spinning for thirty seconds.

We need to establish which requests are affected, where their time goes, and what changed. Logging records events. Monitoring tracks behavior and evaluates conditions we care about. Observability describes how well the system’s outputs let us investigate its internal behavior, including questions we did not anticipate when building the dashboard.

## Connect telemetry to a question

Logs, metrics, and traces provide different views of the same operation. OpenTelemetry supplies APIs, SDKs, and collection mechanisms for producing and exporting telemetry signals. The storage, querying, and visualization destination depends on the backend we choose. [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)

| Question about checkout | Signal to inspect | Bookstore example |
| --- | --- | --- |
| How many requests are failing? | Metrics | Failure rate by operation and outcome |
| Which part of a request was slow? | Trace | Database pool wait within checkout |
| What happened during that operation? | Structured logs | Inventory reservation rejected |
| Are customers receiving receipts? | Workflow metrics and delivery records | Oldest pending receipt and provider outcome |

The investigation becomes easier when these views share service identity, deployment version, and correlation information. A graph can identify a time window, a trace can reveal a slow dependency, and related logs can explain the decision made inside that operation.

## Record events as structured logs

An event such as an accepted order should have a stable name and intentional fields. Here is an illustrative application log.

```json
{
  "timestamp":"2026-11-30T18:42:10Z",
  "severity":"INFO",
  "service":"bookstore-api",
  "deploymentVersion":"example-release-20",
  "event":"order_accepted",
  "requestId":"req_1042",
  "traceId":"4bf92f3577b34da6a3ce929d0e0e4736",
  "orderId":"order_1042",
  "durationMs":185
}
```

A structured logger encodes these fields consistently so the log system can search them without guessing where a sentence ends. Keep units explicit and timestamps consistent. Use monotonic clocks for elapsed durations where the runtime provides them, since wall-clock corrections can distort a subtraction between timestamps.

Log levels need an application policy. Debug can capture detailed troubleshooting context. Info can record selected normal lifecycle events. Warning can identify recoverable degradation, and error can describe an operation that failed. A fatal-level method’s effect depends on the logger and runtime, so check whether it exits the process and how pending records are flushed.

Logging every successful database query at a high level can overwhelm the events we need. Repeating the same exception at the repository, service, handler, and middleware can make one incident look like four. Record failures where the context and ownership justify them, and preserve a cause through the layers.

## Keep diagnostics safe to retain

Define fields to collect, redact sensitive values, encode untrusted input safely, and control access to telemetry. Logs can reveal customer activity and internal infrastructure even when passwords have been removed. Choose retention according to operational needs and applicable obligations. [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

For our bookstore, an order ID and safe failure category can explain a reservation problem. A full address, session cookie, payment payload, or database URL would add exposure without helping that investigation.

Trace attributes and metric labels need the same review. A database instrumentor may capture statements, and an HTTP instrumentor may capture URLs. Inspect the actual emitted data and configuration before assuming automatic instrumentation has selected safe fields.

## Measure traffic latency errors and saturation

Google’s SRE guidance organizes monitoring around latency, traffic, errors, and saturation. Together they connect user experience to system load and capacity. Successful and failed request latency may deserve separate inspection because fast failures can disguise a slow successful path. [Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

For the bookstore, candidate measurements include these.

- Request count by normalized route, method, and outcome.
- Request duration distributions for catalog, search, and checkout.
- Database pool occupancy and wait time.
- Receipt queue depth and oldest pending job age.
- Worker attempts, terminal failures, and provider responses.
- Search indexing lag and search failure rate.

A counter tracks accumulating events. A gauge describes a current value. A histogram describes a distribution through recorded observations. Choose the instrument according to the question being answered.

Avoid labels with a new value for every request, customer, or order. Each label combination creates a distinct time series in Prometheus. A normalized route such as `/orders/{orderId}` keeps the label set bounded, while `/orders/order_1042` can make it grow with traffic. Put operation-specific identifiers in controlled logs or trace attributes when needed. [Prometheus metric and label naming](https://prometheus.io/docs/practices/naming/)

An average duration can hide a slow minority. A p95 describes the point below which approximately 95 percent of the observed durations fall for the population and window being measured. Histograms allow aggregation across instances with suitable bucket design. Averaging instance-level percentiles does not produce a fleet percentile. [Prometheus histograms and summaries](https://prometheus.io/docs/practices/histograms/)

## Follow work across process boundaries

A trace contains spans representing operations and their timing relationships. Checkout might contain spans for loading a cart, waiting for a database connection, reserving inventory, and committing the order.

```mermaid
flowchart LR
    C[Checkout request span] --> P[Database pool wait span]
    C --> T[Order transaction span]
    T --> I[Inventory update span]
    T --> O[Order and outbox write span]
    O -. Durable job context .-> W[Receipt worker span]
    W --> E[Email provider span]
```

Context propagation carries correlation information across network and process boundaries. OpenTelemetry propagators can inject and extract that context so downstream spans can be associated with upstream work. W3C Trace Context is a common wire format. [OpenTelemetry context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)

For queued work, preserve appropriate context in message metadata and follow the messaging instrumentation’s conventions for parentage or span links. A receipt job may begin long after the HTTP request finishes. Its processing duration and its waiting time are separate measurements.

A request ID helps look up an individual interaction. A trace ID correlates spans in a trace. Keep authentication and authorization tied to verified application identity because correlation metadata may originate outside the service.

## Instrument the boundaries and the business operation

Automatic instrumentation can capture HTTP, database, and other supported client operations. Manual spans can describe meaningful application work such as `reserve_inventory` or `calculate_order_total` when that information helps an investigation.

Avoid instrumenting every small function indiscriminately. Extra spans and attributes increase processing and storage costs. Keep span names stable and review sensitive values, cardinality, and export behavior.

Sampling controls which traces are retained. A head sampler decides early and may discard a request that later fails. A tail sampler can use completed trace information, with additional buffering and collection requirements. Choose a policy that supports the incidents we need to investigate within the available telemetry budget. [OpenTelemetry sampling](https://opentelemetry.io/docs/concepts/sampling/)

## Investigate the slow checkout

Suppose a recent deployment increases checkout latency while failure rate remains low. These are hypothetical observations for our bookstore investigation.

First, the request-duration graph shows the change began during the rollout. Separating routes confirms checkout is affected more than catalog browsing. A slow trace then shows that most of its duration occurs before a database connection becomes available.

Pool-wait metrics show sustained contention. Deployment metadata reveals a lower per-process pool limit in the new configuration. Related logs show ordinary order acceptance after the wait, which explains the low failure rate.

We now have a specific change to assess against database capacity and expected concurrency. Restore or revise the setting through the controlled rollout process, then observe pool wait and customer latency. If the trace instead showed a slow query, increasing the pool could add load without addressing the cause.

## Alert on a condition with an action

A dashboard supports investigation. An alert asks somebody to act. Define the affected user operation, evaluation window, severity, owner, and next step. An alert for sustained checkout unavailability has a different urgency from a growing queue whose receipts remain within their delivery target.

Set service objectives from product requirements. For example, a checkout availability indicator needs a defined eligible request population and accepted outcomes. Whether insufficient-stock responses count as successful handling is a product and measurement decision that should be documented.

Keep an alert’s runbook close to its meaning. Include links to the relevant dashboard, recent deployments, trace search, and recovery procedure. Repeated alarms that require no action train the operator to treat the notification sound as background music.

## Check the telemetry pipeline too

Bound export queues, batching, retries, and storage. A telemetry destination outage can otherwise consume application memory or block request processing. Decide how ordinary diagnostic data can be dropped or buffered under pressure, and design separately for records with stricter audit durability requirements.

Send a known test request and confirm the route metric, structured event, and trace context appear where expected. Exercise a failed dependency and check redaction, alert behavior, and correlation. Monitor exporter failures and dropped records so a quiet dashboard does not conceal a broken collection path.

## Lesson connection

This article develops the lesson’s log levels, structured logging, telemetry signals, instrumentation, and request walkthrough. The bookstore measurements, slow-checkout investigation, sampling, and alert examples extend those ideas. [Logging, Monitoring and Observability](https://www.youtube.com/watch?v=5PEuwgLOQQM)

[Previous — Configuration Management](19-configuration-management.md) · [Series index](README.md) · [Next — Graceful Shutdown](21-graceful-shutdown.md)
