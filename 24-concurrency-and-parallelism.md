# Concurrency and Parallelism in Backend Services

*Post 24 of 31 · [Series index](README.md)*

The bookstore asks its database for a book. While the answer travels back, the process could handle another request. Alternatively, it could wait with the intensity of someone watching a kettle. Concurrency gives us a way to make progress during that wait.

Concurrency organizes overlapping work. Parallelism executes work simultaneously using available execution resources. A backend can use either or both, depending on its runtime, workload, and hardware.

## Identify the resource each operation needs

| Bookstore work | Likely pressure | Candidate execution approach |
| --- | --- | --- |
| Fetch catalog rows | Database and network I/O | Async driver or bounded threads |
| Call an email provider | Network I/O and provider capacity | Worker concurrency with rate limits |
| Generate cover thumbnails | CPU, memory, possibly native library work | Bounded processing workers |
| Calculate a small order total | Brief CPU work | Execute directly within the operation |
| Build a large report | Database, CPU, memory, and output I/O | Chunked job with measured limits |

I/O-bound work spends much of its time waiting for external activity. CPU-bound work spends much of its time executing calculations. Real operations often contain both, and a remote database query can be CPU-heavy on the database while the caller waits on I/O.

Measure the relevant process and dependency. The label “I/O-bound” does not give the database permission to ignore its own CPU limit.

## Understand the event loop

An event loop schedules runnable work and resumes tasks when awaited operations can continue. During a nonblocking database call, another task can use the event-loop thread.

```mermaid
sequenceDiagram
    participant A as Request A
    participant L as Event loop
    participant D as Database
    participant B as Request B
    A->>L: Begin catalog lookup
    L->>D: Start nonblocking query
    L->>B: Run another ready task
    D-->>L: Query becomes ready
    L-->>A: Resume lookup
```

`async` syntax does not by itself make an operation nonblocking. A synchronous network client or a long calculation executed on the event-loop thread can delay every other task using that thread. Use compatible libraries and move substantial blocking work through the runtime's supported execution mechanisms.

In Python asyncio, simply calling a coroutine creates a coroutine object. Tasks, task groups, or other scheduling mechanisms arrange execution. Awaiting independent operations one after another still creates a sequential dependency in the calling code. [Python asyncio tasks](https://docs.python.org/3/library/asyncio-task.html)

## Overlap independent operations

Suppose a public book page needs catalog details and an independent recommendation result. If the catalog call takes 80 milliseconds and recommendations take 120 milliseconds, sequential calls contribute about 200 milliseconds. Overlapping them can approach the slower call's duration plus overhead, assuming both have capacity and neither depends on the other.

Those are illustrative timings. Authorization dependencies, cache behavior, contention, and failure policy affect the real operation. A recommendation request that requires the fetched category cannot begin with that category before it exists.

Define what happens when one operation fails. A structured concurrency mechanism can keep child tasks within an owning scope and coordinate their completion and cancellation. Python's `TaskGroup` supports this model, with documented exception and cancellation behavior. [Python task groups](https://docs.python.org/3/library/asyncio-task.html#task-groups)

Detached tasks need an explicit owner, lifecycle, and error path. For durable receipt delivery, the job queue from Post 16 retains the recovery responsibility beyond the lifetime of an HTTP request.

## Threads processes and runtime scheduling

Threads share process resources and can block independently. They also introduce scheduling, memory, and synchronization costs. A bounded thread pool can adapt a blocking I/O library when that fits the application.

Processes provide separate execution environments and can use multiple cores for appropriate workloads. They add startup, serialization, interprocess communication, and memory overhead. A task should do enough work to justify that transfer, and the process pool needs a bounded submission policy.

Python's `concurrent.futures` offers thread and process executors with explicit lifecycle and future interfaces. Supported executors and limitations depend on the Python version. [Python executors](https://docs.python.org/3/library/concurrent.futures.html)

In conventional CPython builds with the Global Interpreter Lock, CPU-bound Python bytecode generally does not gain multicore execution merely by adding threads. Native extensions can release the GIL, and free-threaded builds have different behavior. Choose from the actual interpreter and libraries in deployment. [Python threading and the GIL](https://docs.python.org/3/library/threading.html#gil-and-performance-considerations)

Other runtimes offer their own models. Go schedules goroutines over operating-system threads. JavaScript environments commonly combine event loops with worker and native-operation facilities. The lightweight unit's name does not remove the need to understand where execution and waiting occur.

## Bound the amount of concurrent work

Launching ten thousand requests concurrently can overwhelm a dependency, a connection pool, or local memory. A semaphore, bounded worker pool, or bounded queue can limit active work. Apply the limit at the resource it protects and budget the waiting tasks too.

```text
accept work within the admission budget
acquire an appropriate concurrency permit within the deadline
perform the operation with a bounded timeout
release the permit even on failure or cancellation
report the outcome to the owner
```

A semaphore shared within one process covers that process. Several replicas need an aggregate capacity plan or shared coordination where required. Provider rate limits also measure requests over time, which differs from limiting simultaneous operations.

Track active operations, pending work, waiting duration, timeouts, and dependency outcomes. Increasing concurrency is beneficial only while the system can sustain the resulting load.

## Protect shared state across every relevant boundary

Two tasks can both read inventory as one, then each decide to sell the final copy. Async code can race when one task suspends between reading and writing. Threads and processes introduce further interleavings.

An illustrative lost update looks like this.

```text
task A reads available = 1
task B reads available = 1
task A records one accepted purchase
task B records another accepted purchase
```

A local mutex can protect a local critical section. It cannot coordinate another process or service instance. Our bookstore uses the database's conditional update and transaction boundary to protect inventory across the application fleet.

```sql
UPDATE inventory
SET available = available - $1
WHERE book_id = $2 AND available >= $1
RETURNING available;
```

The application first requires a positive integer quantity. It treats no returned row as reservation failure and coordinates the update with the rest of the order transaction. Database isolation and retry behavior remain part of the design. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

Locks can also deadlock when operations acquire them in inconsistent orders. Keep critical sections focused, define ordering when several locks are needed, and avoid holding a lock across an unnecessary external wait. Channels or message passing can make state ownership clearer while still requiring bounded queues and lifecycle rules.

## Cancellation is a request with consequences

A parent deadline should stop launching work and request cancellation of unfinished children through supported APIs. Cleanup must release permits and connections, and transaction rollback must follow the database client's contract.

Cancelling a local future may fail to stop an already-running thread, process task, or remote side effect. The caller may need to reconcile a result after it stops waiting. A payment or email request still needs the idempotency and ambiguity policy described earlier in the series.

Shutdown must account for the same task ownership. Stop admission, drain bounded active work, and preserve durable jobs for another worker when the deadline expires.

## Check scheduling and failure behavior

- Use the application's normal entrypoint to exercise overlapping independent I/O.
- Add a blocking call and observe event-loop delay in a controlled environment.
- Exhaust the configured concurrency budget and inspect waiting and rejection.
- Race two purchases for one inventory unit across separate service instances.
- Cancel an operation while it holds a permit or transaction.
- Fail one child operation and verify the documented behavior of its siblings.

These checks connect the execution model to the bookstore's actual promises about capacity, cleanup, and accepted purchases.

## Lesson connection

This article develops Sriniously's discussion of I/O and CPU work, threads, event loops, async scheduling, runtime tasks, race conditions, and synchronization. The bookstore concurrency budgets and transaction examples extend the lesson. [Concurrency and Parallelism](https://www.youtube.com/watch?v=bs9MEYRTA30)

[Previous — Scaling and Performance](23-scaling-and-performance.md) · [Series index](README.md) · [Next — Object Storage and Large Files](25-object-storage-and-large-files.md)
