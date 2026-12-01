# Configuration Management for Backend Services

*Post 19 of 31 · [Series index](README.md)*

The bookstore works locally. In production, it connects to the wrong database, waits a full minute for an email provider, and prints enough debug output to qualify as a short novel. The application code is identical. The settings have developed ambitions of their own.

Configuration determines which dependencies a service uses, how much work it accepts, which features it exposes, and what happens when something gets slow. Managing it requires a defined loading process, validation, access controls, and a way to understand what changed during deployment.

## Identify the settings that vary between deployments

Our bookstore has an HTTP API, receipt workers, a database, a cache, and a search index. Each process needs a deliberate set of settings.

| Setting group | Bookstore examples | Decision to document |
| --- | --- | --- |
| Application | Port, log level, request deadline | Type, unit, default, and allowed range |
| Database | Endpoint, credentials, pool limit | Access scope and total connection budget |
| External services | Email endpoint and API key | Environment, timeout, and rotation policy |
| Background jobs | Queue name, concurrency, retry limit | Capacity and failure behavior |
| Feature flags | Revised catalog search | Targeting, fallback, owner, and expiry |
| Security | Allowed origins, signing keys | Validation and change procedure |

The Twelve-Factor App describes configuration as values likely to vary between deployments and recommends supplying such values through the environment. That lets the same application build run with different deployment settings. Internal wiring that belongs to the program can remain in code. [Twelve-Factor configuration](https://12factor.net/config)

Our production database address belongs in deployment configuration. The rule that an accepted order needs a customer and line items belongs in the application’s business model.

## Give each value a contract

A configuration name should reveal what its value means. `EMAIL_TIMEOUT_MS` is easier to interpret than `TIMEOUT`. Define whether a limit is per worker, per process, or shared across the deployment.

Here is a proposed local settings template for the bookstore. Required secrets and endpoints would be supplied separately.

```dotenv
APP_ENV=local
HTTP_PORT=8000
LOG_LEVEL=INFO
REQUEST_TIMEOUT_MS=5000
EMAIL_TIMEOUT_MS=2000
DB_POOL_MAX=10
RECEIPT_WORKER_CONCURRENCY=4
SEARCH_V2_ENABLED=false
```

These numbers illustrate the contract. Workload measurements and dependency limits determine real values.

Validate required fields, types, allowed choices, and relationships before accepting work. A nonempty database URL can still have the wrong scheme. A positive port can still exceed the valid range. A string containing `false` needs explicit boolean parsing because some languages treat any nonempty string as truthy.

A typed settings library can perform parsing and validation. Pydantic Settings, for example, supports environment variables and other sources, with configurable source precedence. Its exact rules depend on the sources and options enabled. [Pydantic Settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)

For our service, validation might express this policy.

```text
HTTP_PORT must be an integer from 1 through 65535
LOG_LEVEL must be a supported level
REQUEST_TIMEOUT_MS must be positive
EMAIL_TIMEOUT_MS must fit the intended call budget
DB_POOL_MAX must fit the deployment connection plan
required production credentials must be present
production dependencies must pass environment policy checks
```

Validate the settings object before constructing clients or starting workers. An error should identify the setting and failed rule while protecting its value. A connection URL often contains a password, which makes printing the whole URL a particularly unhelpful form of helpfulness.

## Make source precedence explicit

A local developer may use a dotenv file. A deployment platform may inject environment variables. A secret manager may provide credentials through a mounted file or runtime API. Command-line options may override selected values.

Document the precedence for the actual loader. For example, our design could load non-sensitive defaults, then deployment settings, then explicit operator overrides, while a dedicated secret source owns credential fields. Avoid allowing an old local file to override a production credential accidentally.

```mermaid
flowchart TD
    D[Documented defaults] --> L[Settings loader]
    E[Deployment settings] --> L
    S[Secret source] --> L
    L --> V[Parse and validate]
    V --> C[Create dependency clients]
    C --> R[Become ready for work]
```

Create one validated settings object at the application boundary and pass the relevant values to components. Repeated environment lookups scattered across handlers make it harder to discover which value a running operation actually used.

Defaults also need intent. A default page size can be convenient. A default production database password would be a remarkably generous invitation. Required credentials should fail validation when absent.

## Protect secrets throughout their lifecycle

Database passwords, email API keys, and signing material require limited access, protected storage and transport, rotation, and revocation. Environment injection is one delivery mechanism. The surrounding process, platform permissions, debugging facilities, and logs still affect exposure.

Use separate credentials for development, staging, and production, and grant each process the permissions it needs. A receipt worker should not acquire catalog administration rights simply because both services share a deployment folder.

Kubernetes Secrets can expose values through environment variables or volumes, but their protection depends on cluster configuration and permissions. Base64 encoding provides a representation for secret data. Encryption at rest and access controls provide separate protections. [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)

Keep usable credentials out of source control. A public example file should contain safe placeholders and field descriptions. If a credential enters repository history, revoke or rotate it and address the affected access paths. Removing the latest line leaves earlier copies in history and potentially elsewhere.

Plan rotation around clients that retain connections or cached credentials. A process may need to reload a secret, rebuild a client, drain old connections, or restart. Signing-key changes may require an overlap period so existing valid tokens remain verifiable under the intended policy.

## Size settings across the whole deployment

Suppose each API process permits ten database connections. Eight replicas can allow up to eighty, before receipt workers, migration jobs, administrative sessions, and rollout overlap are counted. Autoscaling changes that total again.

A per-process setting participates in a deployment-wide capacity calculation. Keep headroom for normal operational tasks and check how the pool opens and retains connections. The exact behavior depends on the driver and pool implementation.

Timeouts also form a hierarchy. An HTTP request deadline, dependency timeout, database statement limit, and worker job deadline need compatible meanings. An email call allowed to wait thirty seconds inside a five-second request budget creates work that can outlive the request.

Coordinate those values with the retry and cancellation behavior from earlier posts. Increasing a timeout can reduce visible timeout errors while increasing the number of resources held by slow operations.

## Give feature flags an operational owner

Our revised search can roll out to a stable customer cohort before wider release. Define how users enter that cohort, what happens when the flag service fails, and which version governs an operation already in progress.

An order should use a consistent policy through its calculation and persistence. Re-evaluating a changing flag halfway through checkout could mix incompatible rules. Capture relevant decisions at the operation boundary, and record a non-sensitive policy version when the workflow needs an audit trail.

Give temporary flags an owner and removal date. Otherwise every completed rollout becomes a permanent fork in the application, preserved for future archaeologists.

## Deploy configuration as a controlled change

Record non-sensitive configuration revisions alongside application versions. Review differences, validate the proposed settings, and roll out gradually where the deployment supports it. Observe the affected behavior and retain a rollback path.

Dynamic reload needs an explicit contract. Parse and validate a complete new configuration, then publish it atomically to the components that support reload. Decide whether invalid updates preserve the last known good version and how operators learn that an update was rejected. Settings that rebuild pools or alter transaction behavior may need a controlled restart instead.

Compatibility matters during rolling deployments because old and new application versions coexist. Add settings with a migration sequence that both versions can tolerate, then remove obsolete values once older processes have drained.

## Exercise the configuration failure paths

- Remove a required credential and verify that startup reports the setting safely.
- Supply an invalid boolean, port, or timeout and check validation.
- Confirm that staging cannot reach production dependencies under its intended permissions.
- Rotate a credential and verify client behavior through the transition.
- Reject an invalid dynamic update and inspect the active configuration revision.
- Scale replicas and check the aggregate dependency connection budget.

The bookstore now has a defined path from supplied settings to a running service. When behavior changes after a deployment, we can inspect the configuration revision alongside the code version and explain what changed.

## Lesson connection

The configuration categories, storage choices, environment differences, security practices, and validation in this article develop Sriniously’s lesson. The bookstore settings, capacity calculations, and rollout examples extend those ideas. Post numbers follow this series’ editorial roadmap. [Production-grade Configuration Management](https://www.youtube.com/watch?v=GR9NtirPXyc)

[Previous — Error Handling](18-error-handling.md) · [Series index](README.md) · [Next — Logging, Monitoring, and Observability](20-logging-monitoring-and-observability.md)
