# The Twelve Factor App Applied to a Backend Service

*Post 28 of 31 · [Series index](README.md)*

The bookstore now has orders, workers, uploads, search, and live updates. It also has a file called `production-final-really-final.env`, which suggests our deployment process could use some supervision.

The Twelve-Factor App describes a methodology for building and operating software delivered as a service. Its principles connect code, dependencies, configuration, processes, and operational behavior. Applied to our bookstore, they help make deployments repeatable and process replacement recoverable. [The Twelve-Factor App](https://12factor.net/)

## I Codebase

Keep the application's code in version control and derive its deployments from that codebase. Development, staging, and production may run different commits, but each deployment should be traceable to the application's revision history. [Factor I](https://12factor.net/codebase)

For the bookstore, an incident report should identify the commit and release running in the affected environment. Editing a Python file directly on one production instance creates behavior that the next deployment can silently erase.

An independently deployed search service can have its own application boundary. Shared code needs an explicit dependency and versioning arrangement. Repository organization alone cannot explain which service version an operator is actually running.

## II Dependencies

Declare dependencies explicitly and isolate execution from unrelated packages installed on the host. This includes language packages and the external tools the application expects to invoke. [Factor II](https://12factor.net/dependencies)

Our thumbnail worker might depend on an image library and native decoding components. A Python requirements file that omits the native components leaves setup dependent on somebody remembering what they installed six months ago.

Use a repeatable dependency-resolution and build process, with appropriate lockfiles, runtime versions, and base-image identity. Rebuild deliberately when applying security updates. The resulting artifact should have a known origin and enough recorded inputs to explain its contents.

## III Config

The original methodology supplies deployment-varying configuration through environment variables. Database endpoints, provider credentials, and public hostnames can differ while the application build remains the same. Internal application wiring belongs with the code that defines it. [Factor III](https://12factor.net/config)

Post 19 established our settings contract. Parse values, validate required fields and relationships, and protect secrets through the platform's access and delivery mechanisms. An environment variable is a way to supply a value, and its security still depends on the surrounding system.

Record a safe configuration revision with the release. If a checkout timeout changes, operators should be able to discover which deployment introduced that value without printing credentials to a log.

## IV Backing services

Treat databases, queues, caches, email systems, and other consumed network services as attached resources addressed through configuration. A compatible local and managed service should be selectable through its resource handle and credentials. [Factor IV](https://12factor.net/backing-services)

Our bookstore might use a development PostgreSQL instance and a managed production PostgreSQL deployment. Both still require compatible schemas, extensions, connection behavior, and supported versions.

Changing a locator works only when the application's actual contract remains compatible. Moving to a database with different transaction semantics requires engineering work. The principle encourages a clear attachment boundary around each dependency.

## V Build release run

The build stage turns a selected code revision and its dependencies into an executable artifact. A release combines that artifact with deployment configuration. The run stage starts processes from the selected release. Releases have unique identities and remain immutable once created. [Factor V](https://12factor.net/build-release-run)

```mermaid
flowchart LR
    C[Versioned source and dependencies] --> B[Build artifact]
    B --> R[Identified release]
    S[Deployment settings] --> R
    R --> A[API processes]
    R --> W[Receipt worker processes]
    R --> J[Authorized administration job]
```

Build the bookstore artifact once, then promote that identified artifact through the intended environments with their settings. Rebuilding separately for production can introduce differences from the artifact that passed staging checks.

A release rollback restores a selected artifact and configuration combination. Database migrations and external effects need their own compatibility and recovery plans. An old application version may be unable to interpret a newly changed schema even when restarting that release succeeds.

## VI Processes

Run the application as stateless processes, keeping durable state in backing services. Temporary memory and disk can support current work, but later requests and jobs must tolerate another process handling them. [Factor VI](https://12factor.net/processes)

For our bookstore, orders and operation identities live in the database. Uploaded bytes live in object storage. Recoverable receipt work lives in the durable job system. A customer's cart cannot depend on the memory of the one API instance that first saw it.

The real-time gateway from Post 26 still owns connection state while it runs. Durable resource state, replay or snapshot recovery, and reconnection behavior let another gateway take over after replacement. Local state is acceptable when its lifetime and loss behavior are explicit.

## VII Port binding

A web application exports its HTTP service by binding to a port. The execution environment connects that listener to the public routing infrastructure. [Factor VII](https://12factor.net/port-binding)

Our API starts its configured HTTP server and listens on the address and port expected by deployment. A reverse proxy or load balancer can provide public routing and TLS termination under the system's security design.

The port value belongs in configuration, and the process must use the correct interface for its environment. A listener reachable only from inside its own network namespace can look perfectly healthy to a local developer while remaining unreachable to the platform routing traffic to it.

## VIII Concurrency

Scale through the process model, assigning different kinds of work to suitable process types. The application can run several web processes and independently choose the worker population. [Factor VIII](https://12factor.net/concurrency)

For the bookstore, more receipt demand can justify additional receipt workers without giving every API instance more background responsibilities. Thumbnail generation may need a different CPU and memory budget from waiting on an email provider.

This connects to Post 24's execution models. Async tasks, threads, and process pools operate within the deployment's resource and dependency limits. Adding processes also increases aggregate database connections and external requests, so scaling requires a whole-system capacity plan.

## IX Disposability

Processes should start promptly and stop gracefully. Startup and termination need predictable behavior so the execution environment can replace or resize the application. Workers must also recover safely when a process disappears abruptly. [Factor IX](https://12factor.net/disposability)

Our shutdown sequence stops admission, drains bounded active work, and releases resources before its deadline. A receipt worker stops claiming new jobs, then finishes or safely releases work under the queue's semantics.

Checkout's transaction and idempotency design remains responsible for interrupted operations. If an order commits before a response is lost, a retry retrieves the accepted outcome. Graceful shutdown improves the ordinary deployment path, while durable recovery also handles the process that never receives a polite stop request.

## X Development production parity

Keep development, staging, and production similar enough that important differences do not appear for the first time after release. The original factor discusses gaps in timing, people, and tools, including the backing services used during development. [Factor X](https://12factor.net/dev-prod-parity)

The bookstore's transaction tests should exercise the PostgreSQL behavior the service relies on. A substitute database can pass a query while behaving differently under contention. The queue's acknowledgment and redelivery behavior deserves the same attention.

Parity does not require copying private customer data onto a laptop. Use controlled data, compatible service behavior, the real migration path, and representative configuration. Document remaining differences so tests and rollout checks target their consequences.

## XI Logs

The application emits logs as event streams, commonly through standard output. The execution environment handles collection, routing, storage, and analysis. Application code should have a clear output contract instead of managing a particular production log directory. [Factor XI](https://12factor.net/logs)

Our structured events include service identity, release identity, safe operation context, and correlation fields. The collection system controls retention and access. Protect credentials and personal information before they enter the stream.

The other telemetry signals from Post 20 complement these events. A log record may explain a failed order, a metric can reveal its frequency, and a trace can identify the dependency that consumed the request deadline. Export queues and shutdown flushing still need bounded resource behavior.

## XII Admin processes

Run one-off administrative work using the application's release, dependencies, and appropriate configuration. Migration scripts and repair commands belong in the maintained codebase, with the same attention to their execution environment as regular processes. [Factor XII](https://12factor.net/admin-processes)

Suppose staff need to reconcile abandoned upload records. A versioned command can reuse the application's object identity rules and cleanup policy. A shell snippet copied from an old chat may have a more imaginative understanding of which files are safe to delete.

Give the command suitable authorization, narrow credentials, an identified release, and useful audit output. For changes that can run partially or be retried, define checkpoints and idempotency. A migration should have a controlled execution policy rather than accidentally running once per API replica during startup.

## Apply the factors to one bookstore release

A practical release review can ask a focused set of questions.

| Area | Evidence to inspect |
| --- | --- |
| Build identity | Source revision, dependency resolution, and artifact identity |
| Configuration | Validated settings, safe revision, and controlled secret delivery |
| State | Durable ownership of orders, jobs, and uploaded objects |
| Process lifecycle | Startup readiness, capacity limits, and bounded shutdown |
| Environment compatibility | Backing-service behavior and migration coverage |
| Operations | Routed logs and authorized administration commands |

These checks bring together decisions made across the series. The bookstore can replace a process, promote a build, or investigate a release while retaining an account of its state and dependencies.

## Series connection

This article develops the Twelve-Factor App topic from the original series roadmap. Each factor links to the methodology's own description, and the bookstore examples connect it to configuration, workers, storage, observability, and shutdown from earlier posts. [Backend from First Principles roadmap](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)

[Previous — Testing and Code Quality](27-testing-and-code-quality.md) · [Series index](README.md) · [Next — OpenAPI](29-openapi.md)

