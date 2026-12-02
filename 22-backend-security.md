# Backend Security for the Bookstore

*Post 22 of 31 · [Series index](README.md)*

Our bookstore lets a customer read an order by supplying its ID. A second customer changes the ID and reads somebody else's receipt. The endpoint has authenticated both users successfully. It has also created a small privacy incident with excellent uptime.

Backend security means enforcing the permissions and data rules at every boundary where less-trusted input meets privileged behavior. For the bookstore, that includes HTTP requests, database access, browser sessions, worker messages, administrative actions, and calls to external services.

## Identify assets and entry points

Start with what the service must protect and who should be able to act on it.

| Asset or operation | Intended access | Example failure |
| --- | --- | --- |
| Purchase history and delivery details | The customer and specifically authorized staff | Reading an order by changing its ID |
| Catalog administration | Catalog staff | A customer calling an unprotected staff endpoint |
| Accepted prices and discounts | Server-side pricing policy | Trusting a total supplied by the browser |
| Passwords and session credentials | Restricted authentication components | Credentials exposed through logs |
| Database and provider accounts | Processes with required privileges | Overpowered credentials used after compromise |
| Receipt and export jobs | Authorized producers and workers | Forged job data producing unauthorized exports |

Trace how these assets move through the system. A background worker or internal API still needs an access and trust model, especially when it can send email, export records, or change order state.

```mermaid
flowchart LR
    C[Client input] --> P[Parsing and validation]
    P --> A[Verified identity]
    A --> Z[Operation and resource authorization]
    Z --> B[Business rules]
    B --> D[(Restricted data access)]
    B --> E[Controlled external calls]
```

The diagram shows responsibilities. The implementation may combine or reorder checks when the operation requires it, but every privileged effect needs a verified basis.

## Authorize the specific operation and object

Authentication establishes a caller's identity under the chosen authentication scheme. Authorization decides whether that caller may perform an operation on the requested resource.

For `GET /orders/{orderId}`, the service can query within the caller's permitted scope. For `POST /admin/books`, it must also verify permission for the administrative function. Object-level and function-level checks address different routes to unauthorized access. Apply a default-deny policy and evaluate permissions on every relevant request. [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

An illustrative ownership-scoped query uses bound values.

```sql
SELECT id, status, created_at
FROM orders
WHERE id = $1 AND customer_id = $2;
```

Here `$2` comes from the verified actor context. A request field such as `customerId` cannot establish ownership merely by naming the desired customer. Staff access needs its own explicit policy.

Field-level permissions matter too. A customer may edit a delivery instruction without receiving permission to edit `paymentStatus`, `discountApproved`, or `role`. Define accepted input fields and output representations rather than copying every request property into a persistence object.

Hard-to-guess IDs reduce casual discovery. Resource authorization provides the actual access decision, including when an ID is obtained through a link, log, or shared screenshot.

## Preserve the boundary between data and commands

SQL injection occurs when untrusted data can change the structure of a query. Use the database driver's parameter-binding interface for values. Map selectable columns and sort directions to known expressions because values and SQL identifiers have different roles. Database accounts should hold only the privileges their operations require. [SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

Command execution needs the same care at another interpreter boundary. Prefer a library API for generating a report or processing a cover image. When invoking a subprocess is necessary, use a fixed executable, pass arguments through the process API, and validate allowed options. Shell metacharacter escaping and program-specific argument behavior can both matter. [OS command injection defenses](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)

Input validation adds constraints on length, type, format, and permitted values. It should support the operation's rules alongside the mechanisms that preserve interpreter boundaries. A customer's apostrophe is a normal character in a name, which makes deleting punctuation a rather poor substitute for parameter binding.

## Store passwords with a password hashing scheme

When the service owns password verification, use a maintained library implementing an appropriate password hashing algorithm such as Argon2id. Follow current guidance for work factors and test the cost against the deployment's capacity. Modern libraries can generate unique salts and encode the parameters with the stored hash. Verification then uses the library's supported interface. [OWASP password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

Plan upgrades so hashes can be rehashed after successful authentication when parameters change. Login rate limits must account for the computational cost of verification. Password recovery also needs expiring, single-use credentials, controlled resends, and an account-enumeration policy.

Authentication libraries and identity providers can supply established mechanisms. Their integration still needs verified configuration, safe redirect behavior, and application authorization.

## Define the session lifecycle

An opaque session identifier typically refers to server-managed session state. A JWT can carry signed claims. Choose a design with explicit issuance, expiry, renewal, logout, account recovery, and compromise response.

A JWT verifier should enforce the expected signing algorithms and trusted keys, validate issuer and audience where applicable, and evaluate expiry and other required claims. Claims also need a freshness policy. A role recorded yesterday may no longer describe today's permissions. Signed JWT content is generally readable unless the token is separately encrypted. [REST security and token validation](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

Short-lived access tokens limit some exposure, while immediate revocation and refresh-token reuse detection require additional design and state. Decide how a customer can end all compromised sessions before the support request arrives.

For browser cookies, configure `Secure`, `HttpOnly`, an appropriate `SameSite` policy, and narrow domain and path scope. Rotate session identity after login or a relevant privilege change, and invalidate it according to logout and expiry rules. Session identifiers belong outside URLs and ordinary logs. [OWASP session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## Protect browser interactions

Cross-site scripting can occur when a stored book review or other untrusted value is interpreted as executable browser content. Use context-appropriate output encoding and safe rendering APIs. If the product permits rich HTML, sanitize it with a maintained, configured HTML sanitizer. A Content Security Policy can add protection alongside those controls. [XSS prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

Cross-site request forgery concerns unwanted authenticated actions when a browser automatically attaches credentials such as cookies. Use the framework's supported CSRF protection and an appropriate token or verified-origin strategy for state-changing requests, with SameSite cookies as part of the design. Keep state changes out of GET handlers. [CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

Configure CORS for the browser origins and credential behavior the application needs. The server still must authenticate and authorize requests from clients, including clients operating outside browser CORS enforcement. This matters for our catalog staff interface just as much as the public shop.

## Bound external access and resource consumption

Suppose staff can import a cover image from a URL. The server will make a network request on their behalf. That feature needs controls over allowed destinations, protocols, redirects, resolved addresses, response size, and timeouts, plus network restrictions around sensitive internal services. Server-side request forgery can turn an innocent import field into access from the server's network position. [SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)

Expensive operations need resource budgets. Limit request bodies, uploaded file sizes, page sizes, query complexity, execution time, concurrency, and queued work. Apply rate limits according to the operation and available identity signals. A login attempt, catalog lookup, and large export have different costs.

Shared IP addresses, proxy forwarding, and multiple application instances affect rate-limit behavior. Trust forwarded client information only from configured infrastructure. A limit that exists only inside one replica changes its effective allowance when the service scales.

## Apply least privilege to deployment

Use TLS for applicable network paths, restrict database and queue access, protect secrets, and expose only the services needed by clients. Disable development debug behavior in production and review dependency and base-image updates.

Separate the permissions of the HTTP API, migration process, receipt worker, and administrative tools. Rotate credentials through the process described in Post 19. Security-sensitive configuration changes deserve the same review and rollout visibility as code changes.

Operational telemetry should record safe authentication failures, denied actions, and relevant administrative changes. Give those records restricted access and intentional retention. Preserve enough context for investigation while excluding credentials and unnecessary personal data.

## Check denied actions through normal entry points

- Customer A cannot read, edit, cancel, or export Customer B's orders.
- A customer cannot invoke catalog administration or set privileged fields.
- Expired, incorrectly issued, or otherwise invalid credentials fail verification.
- Login, logout, renewal, and recovery follow the documented session policy.
- Special characters remain data in database and subprocess operations.
- Stored reviews render safely, and state-changing cookie requests enforce CSRF policy.
- Imports and uploads respect network, size, type, and time limits.
- Deployed permissions prevent each process from exceeding its intended role.

Exercise both the HTTP interface and the underlying privileged operation where alternative entry points exist. The bookstore's access rules then remain testable even as new staff tools and workers are added.

## Lesson connection

This article develops Sriniously's discussion of injection, password storage, sessions, JWTs, rate limits, authorization, XSS, CSRF, and security configuration. The bookstore access model and external-import example extend that material. The linked OWASP references provide implementation detail for each control. [Backend Security](https://www.youtube.com/watch?v=xB1C1xZZW4k)

[Previous — Graceful Shutdown](21-graceful-shutdown.md) · [Series index](README.md) · [Next — Scaling and Performance](23-scaling-and-performance.md)
