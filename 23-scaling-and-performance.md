# Scaling and Performance for Backend Services

*Post 23 of 31 · [Series index](README.md)*

The bookstore has acquired more customers. This is excellent news until every customer decides to visit at once, at which point the checkout spinner becomes our most frequently viewed product.

Performance work starts with a measurable operation, a representative workload, and a target. Scaling adds or reorganizes capacity to serve more work. For our store, the goal is to accept purchases correctly while keeping latency, failure rate, and operating cost within an agreed budget as demand grows.

## Define the workload and the target

Catalog reads, search requests, checkout transactions, and receipt jobs have different resource needs. A server that handles many cached book lookups may still struggle with a much smaller number of contested purchases.

| Measure | What it tells us | Bookstore question |
| --- | --- | --- |
| Latency distribution | Time taken by completed operations | How slow is the checkout tail? |
| Throughput | Completed work per unit time | How many purchases can we accept per second? |
| Offered load | Work arriving or attempted | How much demand is being queued or rejected? |
| Error rate | Outcomes that fail the defined contract | Are retries hiding failed purchases? |
| Saturation | Pressure on a constrained resource | Are requests waiting for database connections? |

Measure successful and failed operations deliberately. A fast rejection can make average latency look healthy while customers stop buying books. Percentiles also need a defined population and time window, and we should examine their sample counts.

For an illustrative stable system completing 100 requests per second with a mean time in the system of 0.2 seconds, Little's Law gives an average of 20 requests in the system. The relationship requires a consistent boundary and stable long-run averages. It cannot predict an arbitrary burst from a single latency measurement. [Little's Law](https://www2.isye.gatech.edu/~jvandeva/Classes/6337/2014/Little%27s%20Law-Published.pdf)

## Find the current bottleneck

Start with the telemetry from Post 20. Is time spent executing application code, waiting on a dependency, acquiring a connection, or sitting in an admission queue? Profile CPU-bound work and inspect traces for distributed waits.

A slow checkout might come from a missing index, an overloaded database, a lock on a popular inventory row, or a synchronous email call. Each observation suggests a different intervention. Adding API replicas can increase pressure on the same constrained database.

Change one relevant factor, compare the same workload, and check correctness alongside timing. Keep the application version, dataset, traffic mix, concurrency, and dependency conditions with the result. A benchmark number with no workload is mostly a number with confidence.

## Remove repeated database work

Suppose a catalog page fetches twenty books and performs another query for each book's authors. That produces twenty-one database round trips. A join or bounded batch query can reduce the trips, though the appropriate result shape and row volume still need inspection.

Use a query plan to evaluate indexes against actual filtering and ordering. Indexes consume storage and add write maintenance. A sequential scan may be appropriate for a small table or a query returning a large share of its rows. `EXPLAIN ANALYZE` executes the statement, which matters especially for writes. [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)

Connection pooling reuses established connections. Set the pool budget across all API and worker instances, including rollout overlap and administrative needs. A larger pool can replace visible application waiting with heavier database contention. Measure both sides of the boundary.

Keep transactions focused. Holding inventory locks while calling an email provider extends contention to a dependency with an independent failure schedule.

## Reuse results with an explicit freshness policy

The catalog can reuse public book details or popular-book lists through the cache design from Post 15. Cover images can use browser and CDN caching with versioned URLs. These choices reduce different kinds of repeated work.

Track the cost of misses as well as hit rate. A cold cache, mass expiry, or cache outage can suddenly expose the database to the full offered load. Bound concurrent fills and define fallback capacity. Checkout still needs authoritative inventory and accepted-price decisions.

Background jobs can move receipt delivery and report generation outside the HTTP deadline. This changes when work occurs and how the user observes it. The worker fleet and downstream provider still need enough capacity to meet the delivery target.

## Choose vertical or horizontal capacity deliberately

Vertical scaling gives an instance more CPU, memory, or other resources. It can be a simple way to relieve a measured constraint, with hardware limits and a larger per-instance failure impact.

Horizontal scaling adds instances and distributes work. The application needs durable shared state, routing, and recovery that tolerate requests landing on different instances.

```mermaid
flowchart LR
    C[Clients] --> L[Load balancer]
    L --> A[API instance A]
    L --> B[API instance B]
    A --> D[(Database)]
    B --> D
    A --> Q[Durable job queue]
    B --> Q
    Q --> W[Bounded worker fleet]
```

Our orders live in the database, uploads live in object storage, and jobs live in a durable queue. Local process memory can hold temporary optimization state, but losing an instance must preserve accepted business operations.

Load balancing also needs to consider uneven request cost, long-lived connections, health, and draining. Round robin, least-connections, and other policies offer different approximations of where capacity remains. A healthy process can still be saturated, so admission policy needs more than an open TCP port.

## Scale the data path with consistency in mind

Read replicas can offload eligible database reads. Asynchronous replication can lag behind the primary, so a customer reading immediately after creating an order may need a path that meets the required read-your-writes behavior. Replica failover and write capacity are separate design questions. [PostgreSQL replication](https://www.postgresql.org/docs/current/warm-standby.html)

Sharding partitions records across database groups. A useful key should distribute the workload and keep important operations local where possible. Hot customers, large tenants, cross-shard queries, uniqueness, and transactions complicate the design. Moving rows later also requires a migration and routing plan.

For our store, splitting by customer would not automatically distribute contention on one popular book's inventory. Choose partitioning from access patterns and invariants, then verify the actual distribution.

## Bound overload before it spreads

A queue absorbs temporary mismatches between arrival rate and processing capacity. Sustained excess demand makes its waiting time grow. Unlimited queues and repeated retries can consume resources long after a request stops being useful.

Apply bounded concurrency, request deadlines, queue limits, backpressure, and selective load shedding. Preserve capacity for essential operations when degrading optional features. Google SRE's overload guidance discusses protecting systems through measured limits and controlled rejection. [Handling overload](https://sre.google/sre-book/handling-overload/)

Autoscaling responds after observation, scheduling, and startup delays. New instances can also produce cold-cache traffic or extra database connections. Choose scaling signals that reflect the bottleneck and test how capacity arrives during a burst.

## Include architecture and cost in the decision

A service split can allow independent scaling of search or media processing, but introduces network calls, deployment coordination, and distributed failure paths. A modular application can also run several replicas and separate worker processes.

Serverless execution can provide managed scaling under platform-specific limits. Cold starts, connection bursts, execution limits, and downstream capacity remain part of the workload model. Compare total cost and operational behavior for the work the store actually performs.

## Verify capacity under realistic failure

- Run a representative mix of reads, search, and checkout with realistic data and hot items.
- Increase arrival rate while watching latency, completion rate, queue age, and errors.
- Exercise cold caches, slow dependencies, an instance loss, and a rolling deployment.
- Verify that accepted orders, inventory, and retry identities stay consistent.
- Compare operating cost at the target load and confirm recovery when load falls.

The resulting capacity estimate should say what workload was sustained, which guarantees held, and which resource reached its limit. That gives the next scaling decision a concrete starting point.

## Lesson connection

This article combines the two scaling lessons into the series' single roadmap entry. Latency, throughput, database tuning, caching, load balancing, replicas, background work, and architecture choices come from those lessons. The bookstore workload and capacity examples extend them. [Scaling and Performance Part 1](https://www.youtube.com/watch?v=z7kt_p44rjs), [Part 2](https://www.youtube.com/watch?v=sOhAopEwjH4)

[Previous — Backend Security](22-backend-security.md) · [Series index](README.md) · [Next — Concurrency and Parallelism](24-concurrency-and-parallelism.md)
