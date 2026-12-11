# DevOps for Backend Engineers From Commit to Recovery

*Post 31 of 31 · [Series index](README.md)*

Our bookstore has survived thirty posts, several simultaneous customers, and a payment notification with a poor sense of timing. It is ready to meet production, where the customers are real and the restart button is not a business continuity plan.

The final step is making the service something a team can release, observe, and recover. DevOps connects software development with its operation through shared ownership, repeatable delivery, and feedback from running systems. For a backend engineer, that means understanding what happens after the code leaves the editor.

This is a proposed operating approach for our fictional bookstore, not a claim that this repository contains a deployed application. The examples connect the engineering decisions developed throughout the series.

## Own the path from change to customer

A checkout change crosses several boundaries: reviewed source, automated checks, a built artifact, deployment configuration, database state, and live traffic. Each boundary needs an owner and an observable outcome.

For the bookstore, a release should answer four questions: which code is running, which configuration it uses, whether customers can place orders, and how we recover if they cannot. A successful build answers only the first part of that story.

Start with an operating platform the team can support. A managed application service may be enough for the API and worker. Containers and Kubernetes can be useful, but choosing them creates operational responsibilities as well as capabilities. Complexity needs a job description.

## Separate integration from deployment

Continuous integration checks changes as they join the shared codebase. Continuous delivery keeps a validated release ready for deployment; continuous deployment goes further by automatically releasing changes that pass the required gates.

GitHub Actions is one platform for automating builds, tests, and deployments through event-triggered workflows composed of jobs and steps. The platform supplies execution machinery; the team defines the checks and release policy. [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)

For our bookstore, a useful integration pipeline checks formatting, types where used, business rules, database interactions, and the API contract. It should catch two customers buying the last copy, rather than merely prove that a controller returns a dictionary. Revisit [testing and code quality](27-testing-and-code-quality.md) for those boundaries.

```mermaid
flowchart LR
    C[Reviewed commit] --> T[Automated checks]
    T --> B[Versioned build artifact]
    B --> S[Staging validation]
    S --> P[Controlled production rollout]
    P --> O[Customer and system signals]
    O --> D[Continue pause or recover]
    D --> C
```

The diagram is a feedback loop. A release process that cannot stop after receiving bad signals is automation with unusually strong opinions.

## Build an identifiable artifact

Build the bookstore application once for the intended runtime platform and promote that artifact through environments. Record the source commit, dependency versions, build identity, and artifact digest. Keep deployment configuration separate, as discussed in [the Twelve-Factor App](28-the-twelve-factor-app.md).

If using a container, distinguish the image from a running container. The image packages the application and its runtime dependencies; it does not preserve database state or define the entire network environment. Keep customer uploads in durable storage, not the container's writable layer.

Treat dependency locking and base-image selection as inputs to reproducibility. A pinned version is not a permanent security plan: update dependencies deliberately, rebuild, and retain enough release history to identify affected artifacts.

For the bookstore, an investigation should be able to connect an order error to the exact release that handled it. A tag named `latest` is not enough evidence by itself.

## Control configuration and deployment access

Validate required configuration before accepting traffic. Separate staging and production credentials, payment accounts, and webhook destinations. A realistic staging environment should not quietly send real receipts or charge real customers.

Version infrastructure definitions where practical, review proposed changes, and protect any state files that contain sensitive data. Record emergency changes and reconcile them with the declared configuration afterward. Otherwise the next deployment can undo a repair nobody knew existed.

Deployment credentials need limited permissions. On supported cloud providers, GitHub Actions can use an OIDC trust relationship to obtain short-lived credentials rather than storing a long-lived cloud key. Restrict that trust to the intended repository and deployment context, and keep the cloud role narrowly scoped. [GitHub Actions and OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect)

The production application identity should not automatically inherit the deployment identity's privileges. Our order API needs its own limited database and service access.

## Treat schema changes as releases too

Application rollback does not reverse a database migration. If a new release drops a column that the old release needs, switching the application artifact back may simply produce an older error message.

For the bookstore, use a compatible sequence when renaming an order field:

1. Add the new field while preserving the old one.
2. Deploy code that maintains the required compatibility during the transition.
3. Backfill existing records in bounded, resumable batches.
4. Verify completeness and switch readers deliberately.
5. Remove the old field only after old application versions and consumers no longer need it.

This expand-and-contract approach requires testing the actual intermediate states. Consider lock duration, table size, concurrent writes, and what happens when a backfill stops halfway through. Run migrations through an authorized, coordinated process rather than letting every API replica race to perform them at startup.

The same compatibility question applies to workers and queued payloads. An older worker may consume a job created by newer code while both versions coexist.

## Make startup and shutdown intentional

Readiness asks whether an instance should receive traffic. Liveness asks whether restarting it may help. Startup checks allow initialization to finish before other probes judge it. Kubernetes provides these distinct probe mechanisms; other platforms offer related controls. [Startup, readiness, and liveness probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

For the bookstore, an instance loading required configuration should remain unready. A database outage should not automatically trigger a liveness restart of every API instance: restarting processes does not repair the database and can add reconnection pressure.

During replacement, stop routing new work to the departing instance and give accepted work a bounded opportunity to finish. Workers need a safe way to release or recover unfinished jobs. The [graceful shutdown post](21-graceful-shutdown.md) develops that lifecycle in detail.

## Roll out gradually and define when to stop

A rolling deployment replaces instances incrementally. Blue-green deployments prepare a parallel environment before switching traffic. A canary exposes a limited share of traffic to a candidate release before broader promotion. Each needs capacity planning and a useful comparison signal.

Kubernetes Deployments support controlled rolling updates and revision rollback. Those controls manage application rollout; they do not undo external side effects or restore data. [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

For our bookstore, compare checkout errors, latency, database pressure, and worker backlog against an appropriate baseline. Define the observation window and stop criteria before starting. A tiny canary receiving no checkout traffic has not demonstrated checkout safety.

Keep recovery choices explicit: pause promotion, route traffic back, disable a problematic feature, or deploy a compatible fix. Test those actions. A rollback plan that depends on remembering last month's image name is a memory exercise conducted under unfavorable conditions.

## Measure customer outcomes

A service-level indicator measures a behavior; a service-level objective sets a target for that behavior over a defined window. Choose measures tied to user needs rather than treating every available metric as equally important. [Google SRE on service-level objectives](https://sre.google/sre-book/service-level-objectives/)

For the bookstore, define what constitutes an eligible checkout attempt and a successful outcome. Separate expected validation failures from service failures, and do not let server crashes disappear from the measurement denominator. Track asynchronous outcomes such as webhook processing delay separately from HTTP acceptance latency.

An error budget expresses how much failure the chosen objective permits. If customer impact is consuming that budget quickly, investigate and slow risky changes. The objective is a decision tool, not a decorative percentage beside a green dashboard.

Capacity planning belongs here too. More API instances can create more database connections and deepen contention. Set resource limits, bound concurrency, watch queue age, and measure cost alongside useful throughput. [Scaling and performance](23-scaling-and-performance.md) explains why the busiest resource determines what extra replicas actually achieve.

## Practice restoration and incident response

Choose backup methods that fit the database and recovery requirements. PostgreSQL documents SQL dumps, filesystem-level backups, and continuous archiving as different approaches with different assumptions. A replica is not a substitute for independent recovery history when a bad change is replicated too. [PostgreSQL backup and restore](https://www.postgresql.org/docs/current/backup.html)

For the bookstore, define the acceptable data-loss window and restoration time, then test them by restoring into an isolated environment. Check orders, payment associations, durable jobs, and stored objects together. Prevent the restored environment from sending old customer emails or repeating payments. Reconciliation may be needed because restoring our database does not rewind the payment provider.

During an incident, assign responsibility for coordination, investigation, and communication. Keep a timeline and prioritize restoring service while preserving useful evidence. Google SRE's incident-management guidance explains why coordinated roles work better than several people making untracked changes at once. [Managing incidents](https://sre.google/sre-book/managing-incidents/)

A bookstore runbook should identify the owner, recent releases, dashboards, safe mitigation actions, and escalation path. After recovery, turn findings into concrete improvements: a missing alert, an unsafe migration, an untested restore procedure, or a dependency limit nobody measured.

## Bring the bookstore back to its first request

The series began with an HTTP request. Following it exposed routing, serialization, validation, authorization, storage, transactions, caching, workers, search, and failure handling. Later posts connected that behavior to deployment, observability, API contracts, and event delivery.

The final operating question is whether someone else can change and run that service without relying on undocumented knowledge. Can they identify a release, explain an order's state, recover work after a crash, and restore data with a measured procedure?

Those questions give the earlier concepts a shared purpose. A backend is code, data, and the ongoing responsibility for what customers experience. Our fictional bookstore finally has an operating plan. Its accounting department may still object to the lack of actual books.

## Series connection

This final article develops the DevOps topic from the original roadmap using official platform documentation and operational references. The 31-post series follows an editorial roadmap inspired by Sriniously's playlist; it is not a claim that each post transcribes a separate lesson. [Backend from First Principles roadmap](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)

[Previous — Webhooks](30-webhooks.md) · [Series index](README.md) · End of the 31-post series
