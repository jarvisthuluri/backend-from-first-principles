# Testing and Code Quality for Backend Services

*Post 27 of 31 · [Series index](README.md)*

The bookstore's checkout test passes. It creates an order, returns a success response, and leaves everyone feeling productive. Then two customers buy the last copy at the same time. Our test has verified a considerably quieter bookstore than the one we operate.

Testing starts with the behavior the service promises. Code quality determines how easily we can understand, change, and verify that behavior. For our bookstore, the important promises include correct prices, authorized access, consistent inventory, and safe recovery after an interrupted request.

## Turn requirements into observable outcomes

A useful test describes a situation, invokes the relevant operation, and checks the result that matters to its caller or the business.

| Promise | Scenario | Outcome to inspect |
| --- | --- | --- |
| Prices come from the server | Client submits a cheaper total | Accepted amount follows the pricing policy |
| Purchase history is private | Customer A requests Customer B's order | Access is denied under the visibility policy |
| Inventory cannot be oversold | Two purchases compete for one unit | At most one purchase is accepted |
| Retries preserve operation identity | Accepted checkout response is lost | Retry retrieves the existing order |
| Orders and inventory commit together | Line-item persistence fails | Transaction leaves no partial purchase |
| Receipts remain recoverable | Publisher crashes after enqueueing | Repeated delivery follows the worker's duplicate policy |

These scenarios identify the observations that would expose a regression. Checking that a particular helper was called can support a test, but it should have a clear relationship to the promise being protected.

## Choose a test boundary that can observe the failure

Unit tests exercise a focused piece of logic with controlled inputs and dependencies. Integration tests exercise collaborating components, such as the checkout service and PostgreSQL. API tests enter through the HTTP interface, while end-to-end tests can include the browser and deployed services.

The terminology varies between teams, so document what each suite actually starts and replaces. A test named `integration` may still use an in-memory repository and exercise no database behavior.

```mermaid
flowchart TD
    P[Identify a service promise] --> F[Describe a failure that would break it]
    F --> B[Choose a boundary that exposes the failure]
    B --> S[Arrange controlled state]
    S --> A[Act through the relevant entrypoint]
    A --> O[Assert outcomes and durable effects]
```

Our pricing calculation benefits from fast focused tests. Inventory contention needs independent database sessions. An authorization check needs coverage through the actual route and application operation that enforce it. A browser checkout journey checks that the UI and API agree on what accepted means.

Keep enough coverage at each relevant boundary to catch its failure modes. A single broad browser test can miss detailed policy cases, while isolated function tests can miss a broken route binding or migration.

## Make pricing examples precise

Suppose the bookstore applies a ten-percent discount to an eligible USD line containing two copies at 1,800 cents each. The subtotal is 3,600 cents, the discount is 360 cents, and the accepted amount before tax and shipping is 3,240 cents.

That example can become a focused check of the pricing policy. Add cases for zero discount, eligibility boundaries, supported quantities, and the rounding rule chosen by the product. Expected values should come from the rule or an independently calculated example. Copying the implementation's formula into the assertion can reproduce its mistake with impressive consistency.

Parameterized tests express a shared behavior across named input and output cases. In pytest, parameterization runs the test for each declared case and can provide useful case identifiers in failures. [pytest parameterization](https://docs.pytest.org/en/stable/how-to/parametrize.html)

Property-based testing explores values within a defined input domain. Hypothesis generates examples and can reduce a failing example to something easier to investigate. Suitable properties might include a nonnegative payable amount under the accepted discount policy, or preservation of an accepted order snapshot after later catalog edits. State the permitted domain carefully so the property matches the product's rules. [Hypothesis documentation](https://hypothesis.readthedocs.io/en/latest/)

## Keep setup controlled and cleanup reliable

Tests need customers, books, inventory, and sometimes a clock or provider stub. Create the minimum state needed to explain the scenario, with explicit differences between cases.

Fixtures can provide reusable setup and cleanup. Their scope controls sharing, which affects performance and isolation. pytest supports yield-based cleanup and other finalization mechanisms. Arrange resource ownership so cleanup still occurs when a test fails. [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)

Database tests can use isolated databases, schemas, or another deliberate cleanup scheme. Transaction rollback can isolate many cases, but workers or separate connections may commit outside the test's transaction. Pick a scheme that includes every process participating in the test.

Apply the actual migrations to the test database and exercise upgrades from representative existing data when a schema change needs that guarantee. A schema created from a model definition alone can skip the migration path that production will use.

## Replace dependencies where the replacement has a defined contract

A fake email provider can return success, reject a request, time out, or record accepted sends. Those behaviors let a test explore the worker's decisions without sending real customer email.

Mocks can also check interactions and inject failures. Python's mock library supports specifications and autospeccing to constrain interfaces, which helps detect some incorrect calls. It still needs configuration that reflects the dependency's real behavior. Patch the name at the location where the code under test looks it up. [Python unittest.mock](https://docs.python.org/3/library/unittest.mock.html)

An in-memory repository cannot establish PostgreSQL's locking, constraint, or isolation behavior. Keep tests against the actual dependency where those semantics are part of the promise. Provider sandboxes or controlled contract checks can supplement local doubles for external APIs, with their documented limitations.

## Test the last-copy race deliberately

Two sequential requests do not reproduce concurrent contention. Arrange two independent sessions and coordinate them so they reach the relevant competing operation. A barrier or a controlled hook can expose the intended interleaving more reliably than hoping two threads happen to overlap.

Our illustrative scenario has these observations.

```text
arrange one available unit and two independent customer operations
start both operations against the same inventory record
coordinate the competing reservation attempts
wait for both operations to finish within a test deadline
inspect the accepted outcomes and committed records
assert exactly one accepted order and zero remaining inventory
assert the unsuccessful operation left no partial order
```

This scenario assumes both requests are otherwise eligible and infrastructure failures are controlled. If the application supports transaction retries, let the test exercise that contract and retain bounded completion.

PostgreSQL's isolation level affects visibility and conflict behavior, so run with the level and query patterns used by the service. Passing the same scenario against a substitute database would leave that guarantee unverified. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

## Inject failure at the durable boundaries

Place failures where recovery changes meaning. Before commit, checkout should roll back its database effects. After commit but before the response, the order can exist and a retry should recover its outcome. After a provider accepts a send but before the worker records completion, the worker must follow its ambiguity policy.

Assert durable state as well as the returned error. A response saying “failed” does not prove inventory was restored, just as a timeout does not prove that the remote operation never happened.

For real-time updates, check snapshot and subscription handoff, duplicates, replay gaps, and session expiry. For uploads, check unauthorized finalization and the identity of the exact bytes approved for download. The preceding articles supply concrete failure boundaries to exercise.

## Treat flaky failures as diagnostic work

Flaky tests can depend on shared state, arbitrary sleeps, uncontrolled clocks, test order, or resources left behind by another case. They can also expose a real race in the application.

Record enough information to reproduce the failure, replace timing guesses with explicit conditions and deadlines, and isolate state. A retry may help identify intermittent behavior, while repeated reruns alone can hide an unresolved defect. pytest's guidance discusses causes and management of flaky suites. [pytest flaky tests](https://docs.pytest.org/en/stable/explanation/flaky.html)

If a test is quarantined, give the issue an owner and preserve visibility of the missing protection. A permanently skipped inventory test is a business decision disguised as a decorator.

## Use quality tools to answer specific questions

Formatting and linting make code more consistent and catch defined classes of mistakes. Type checking can reveal incompatible interfaces and invalid assumptions where annotations and tool configuration provide enough information. Ruff supplies linting and formatting for Python, while mypy provides static type checking. [Ruff documentation](https://docs.astral.sh/ruff/), [mypy introduction](https://mypy.readthedocs.io/en/stable/getting_started.html)

Readable names, explicit operation boundaries, focused functions, and visible resource ownership make failures easier to reason about. During review, inspect behavior for older data, partial failure, retries, and concurrent callers. Tests are easier to maintain when the code exposes those decisions clearly.

Coverage identifies exercised code. Branch coverage also tracks whether alternative control-flow paths were taken. A high percentage can still accompany weak assertions, so use uncovered paths to ask what behavior lacks a check. [coverage.py branch coverage](https://coverage.readthedocs.io/en/latest/branch.html)

## Put checks into the change workflow

Run fast local checks while developing. Run the relevant integration and API suites in an isolated environment before accepting the change. Reserve broader deployment, load, and recovery checks for the behavior and risk they address.

When a defect is found, capture a focused failing scenario, apply the fix, and verify the behavior through the entrypoint that exposed it. Keep failure output understandable enough that the next maintainer can tell which promise broke.

The bookstore's test suite can then describe its actual responsibilities, including the busy and interrupted cases. We can change checkout with a clearer account of what must continue to hold.

## Series connection

This article develops the testing and code-quality topic from the original roadmap using the tool documentation linked above. The bookstore scenarios build on the series' transaction, authorization, retry, upload, and real-time delivery designs. [Backend from First Principles roadmap](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)

[Previous — Real-Time Backend Systems](26-real-time-backend-systems.md) · [Series index](README.md) · [Next — The Twelve-Factor App](28-the-twelve-factor-app.md)
