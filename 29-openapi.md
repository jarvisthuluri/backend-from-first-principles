# OpenAPI and the Contract Between Backend and Client

*Post 29 of 31 · [Series index](README.md)*

The bookstore's checkout endpoint works. The frontend developer would now like to know what it accepts, what it returns, and whether `quantity` means books or optimism. These are reasonable questions to answer before release day.

An API needs an explicit agreement between its provider and its consumers. OpenAPI gives that agreement a machine-readable form. This post applies it to the bookstore, including a complete small description, security expectations, compatibility decisions, and checks that keep documentation connected to running code.

## What OpenAPI describes

OpenAPI is a standard for describing HTTP APIs independently of the programming language that implements them. A description can be written in YAML or JSON and used by people and tools. Its vocabulary covers operations, inputs, outputs, and security requirements. [OpenAPI Specification](https://spec.openapis.org/oas/v3.1.1.html)

For the bookstore, the practical question is whether someone can build a checkout client without reading our controller. They need to understand what counts as an order, which fields they provide, how failures appear, and what happens when they retry.

OpenAPI and Swagger are related names readers will encounter. OpenAPI names the specification; Swagger UI is one tool that renders a description as interactive documentation. The page with expandable endpoints is a view of the contract. [Swagger UI](https://swagger.io/open-source/swagger-ui/)

## Agree on the checkout behavior first

Before writing YAML, write down the decisions the YAML must communicate. Here is a deliberately small design for our example:

| Question | Bookstore decision |
|---|---|
| Operation | `POST /orders` |
| Caller | An authenticated customer |
| Input | One book ID and a positive integer quantity |
| Success | `201` with the order ID and accepted quantity |
| Invalid input | `400` with a stable error code and message |
| Missing or invalid credentials | `401` |
| Insufficient stock | `409` |

These are choices for this example, not a universal checkout standard. A larger order could contain multiple line items. Another API might use a different validation status. What matters is making the chosen behavior consistent across implementation, documentation, and client expectations.

The response also needs an honest meaning. In this example, creating an order does not promise that payment has settled or a receipt email has arrived. Those transitions need their own documented behavior.

## A small complete description

This example intentionally targets OpenAPI 3.1.1. It is a chosen format version, not a claim about the newest release. Match the format to the tools your team actually supports.

```yaml
openapi: 3.1.1
info:
  title: Bookstore Orders API
  version: 1.0.0
servers:
  - url: https://api.bookstore.example
paths:
  /orders:
    post:
      operationId: createOrder
      summary: Create an order for one book
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrder'
            example:
              book_id: book-42
              quantity: 2
      responses:
        '201':
          description: Order created; payment and delivery are separate steps
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '400':
          $ref: '#/components/responses/InvalidRequest'
        '401':
          description: Missing or invalid bearer credentials
        '409':
          description: Insufficient stock for the requested quantity
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApiError'
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
  schemas:
    CreateOrder:
      type: object
      additionalProperties: false
      required: [book_id, quantity]
      properties:
        book_id:
          type: string
          minLength: 1
        quantity:
          type: integer
          minimum: 1
    Order:
      type: object
      required: [id, book_id, quantity]
      properties:
        id:
          type: string
        book_id:
          type: string
        quantity:
          type: integer
          minimum: 1
    ApiError:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
        message:
          type: string
  responses:
    InvalidRequest:
      description: Malformed JSON or invalid order fields
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ApiError'
```

The `.example` address is illustrative. This description is documentation for a proposed operation; it does not create a server or implement checkout.

## Read the document from the outside inward

The top-level `openapi` field identifies the description format. `info.version` identifies this API description's version. Neither automatically creates a URL version or defines a compatibility policy. The `paths` section groups operations by route; `operationId` gives the operation a stable identifier that tools can use. [OpenAPI document fields](https://spec.openapis.org/oas/v3.1.1.html#openapi-object)

Our request body has two distinct requirements: the body must exist, and the object must contain `book_id` and `quantity`. The schema defines the latter. An example showing both fields would not, by itself, make either mandatory.

Schema properties describe fields; the `required` list makes their presence mandatory. `additionalProperties: false` rejects unlisted request fields under this schema. Here, rejecting an accidental `quanity` field helps callers notice the typo. This is an intentional strictness decision, with consequences when evolving the request. [JSON Schema object rules](https://json-schema.org/understanding-json-schema/reference/object)

The response schema deliberately permits additional properties. That leaves room for response additions, although consumer compatibility still depends on how clients deserialize and validate responses.

## Parameters belong in the right place

For a later `GET /orders/{order_id}`, the order identifier belongs in a path parameter. A listing filter such as `GET /orders?status=pending` belongs in a query parameter. Headers and cookies have their own parameter locations. A path parameter must be marked required. Request bodies are described separately. [Parameters and request bodies](https://learn.openapis.org/specification/parameters.html)

For each bookstore listing operation, specify pagination defaults, maximum page size, and whether a cursor is opaque. Otherwise two clients can interpret the same endpoint differently while both believing they read the documentation.

## Reuse models without hiding their meaning

In the example, `$ref` points to reusable schemas and a reusable response. This keeps the same error structure from being rewritten independently for every endpoint. [Reusing descriptions](https://learn.openapis.org/specification/components.html)

Reuse is useful when concepts really match. Our creation request excludes an order ID because the service assigns it. Reusing the response model as the request would blur who controls that value. Similarly, an internal database record might contain staff notes that should never appear in a public order response.

Review a model's audience and ownership before sharing it across operations. A shorter specification is not automatically a clearer contract.

## Describe failures as carefully as success

Responses associate outcomes with status codes and can describe the returned content and media type. The example gives clients a reusable error shape for invalid requests and insufficient stock. [Message body descriptions](https://learn.openapis.org/specification/content.html)

For this bookstore, clients should branch on a stable code such as `insufficient_stock`, not the exact punctuation of the human-readable message. Document those supported codes as the implementation grows. A `409` response also needs recovery guidance: refresh availability and let the customer revise the order.

Describe retry behavior separately. Retrying a checkout after a timeout can create a duplicate unless the service implements a documented deduplication mechanism. Merely adding an `Idempotency-Key` header to a description would not supply storage, concurrency control, or retention semantics. The [business logic post](14-business-logic.md) explains why those rules belong in the service.

## Security declarations need enforcement

The `bearerAuth` scheme describes HTTP bearer authentication. Referencing it in an operation's `security` list declares that operation's requirement. Defining a scheme alone does not apply it. [Describing API security](https://learn.openapis.org/specification/security.html)

The bookstore still needs to validate credentials and authorize the customer. A valid token does not permit reading another customer's order. The backend must enforce ownership for each request, as discussed in [authentication and authorization](06-authentication-and-authorization.md).

Use synthetic examples in documentation. Interactive documentation may send real requests to the configured server; a convenient checkout button deserves an appropriate test environment.

## Keep the contract connected to releases

Teams can design the description before implementation or generate it from route definitions and models. In either workflow, assign ownership and review the public behavior deliberately. Generated documentation can faithfully reproduce a mistake.

```mermaid
flowchart LR
    C[Reviewed API contract] --> D[Rendered documentation]
    C --> T[Contract checks]
    I[Backend implementation] --> T
    T --> R[Release decision]
```

For our bookstore, I would make the release checks answer concrete questions:

1. Can a parser read the description and resolve every reference?
2. Do the examples satisfy their schemas?
3. Does a running checkout operation accept the documented request?
4. Do success and failure responses match the promised shapes?
5. Do ownership and stock rules hold under integration tests?
6. Does the change remain compatible with supported clients?

These are complementary checks. A syntactically valid description cannot establish that two simultaneous purchases preserve stock. The [testing post](27-testing-and-code-quality.md) covers checks around behavior and dependencies.

## Review compatibility from the client's side

Suppose checkout starts requiring `delivery_method`. Old clients cannot supply a newly mandatory field, so that change needs a migration plan. Renaming `book_id` has a similar effect. Adding a response enum value can also surprise a client whose switch statement assumes an exhaustive set.

For each proposed change, test representative existing clients and record the rollout order. Keep older behavior available for the promised support period, and publish a useful migration explanation. A version number without that policy is mostly a label with good intentions.

An accurate contract makes these decisions reviewable before clients discover them during checkout. Our bookstore already has enough fictional customers to disappoint.

## Series connection

This article develops the OpenAPI topic in the series roadmap using the specification and its official learning materials. It connects earlier posts on HTTP, validation, authorization, errors, and testing. [Backend from First Principles roadmap](https://www.youtube.com/watch?v=0Rwb4Xmlcwc)

[Previous — The Twelve-Factor App](28-the-twelve-factor-app.md) · [Series index](README.md) · [Next — Webhooks](30-webhooks.md)

