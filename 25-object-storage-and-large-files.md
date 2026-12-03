# Object Storage and Large Files in Backend Services

*Post 25 of 31 · [Series index](README.md)*

Our bookstore saves a cover image on the API server's disk and stores its path in the database. The next request lands on another server, which has never heard of the image. Horizontal scaling has introduced us to the concept of other computers.

Object storage gives the application an API for storing and retrieving objects independently of an individual API instance. For the bookstore, it can hold cover images, publisher uploads, generated receipts, and large exports, with access and lifecycle rules suited to each kind of file.

## Understand the storage interface

Block storage exposes blocks that a filesystem or other software can organize. File storage exposes a filesystem interface. Object storage commonly exposes operations over objects identified by a bucket and key.

An object contains bytes and associated metadata. A key such as `covers/book_42/version_3.webp` identifies it within a bucket. Slash-separated prefixes can resemble folders, while the actual namespace and features depend on the provider and bucket type. [Amazon S3 objects and buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

| Bookstore record | Database responsibility | Object storage responsibility |
| --- | --- | --- |
| Cover image | Book association and publication state | Original bytes and generated variants |
| Private receipt PDF | Order ownership and permitted access | PDF content and object version |
| Publisher upload | Upload owner, limits, validation state | Uploaded bytes awaiting inspection |
| Large export | Job status, owner, expiry | Completed download object |

Store stable object identity in the database. A temporary signed download URL can expire and should be generated when the authorized caller needs access.

## Choose keys and overwrite behavior deliberately

Let the server allocate a key within the caller's permitted scope. User-provided filenames can be retained as safe display metadata when needed, while identity, extension handling, and path-like values follow explicit validation.

Versioned or unique keys help prevent an upload from overwriting a currently published image. If concurrent edits target the same logical object, use provider-supported preconditions or version checks and define how conflicts appear to the application.

Keep private customer files under private access policies. A name that is difficult to guess is still a name somebody can share. Downloads need an authorization policy and controlled delivery path.

Provider consistency guarantees matter too. Amazon S3 documents strong read-after-write consistency for relevant object operations. Other systems, cache layers, and cross-region workflows can behave differently. A consistent object write also leaves the database update as a separate operation. [S3 consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)

## Select the upload path

The API can stream an upload to storage, which allows application mediation while consuming API bandwidth and connections. Streaming reduces the need to buffer the whole file, but the request still occupies capacity and must fit the limits of every proxy and server in the path.

A direct upload lets the browser send bytes to object storage after the application authorizes an upload intent.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Bookstore API
    participant S as Object storage
    participant W as Validation worker
    C->>A: Request an authorized upload
    A-->>C: Upload ID and restricted upload capability
    C->>S: Upload bytes
    C->>A: Request upload finalization
    A->>S: Inspect stored object identity and metadata
    A->>W: Queue required content validation
    W->>A: Record approved or rejected state
```

A presigned S3 URL grants a time-limited operation using the signer's permissions. It can be reused while valid, and uploading to an existing key can replace that object. Treat the URL as a bearer capability and limit its key, method, lifetime, and signed conditions. [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

Use a provider mechanism that can enforce required constraints. S3 POST policies, for example, support conditions including a content-length range. A generic signed PUT does not automatically enforce every application-level size and content rule. [S3 POST policy conditions](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/sigv4-HTTPPOSTConstructPolicy.html)

Browser CORS rules must allow the intended origin, methods, and necessary headers. CORS configuration works alongside the storage authorization policy and the application's ownership checks.

## Make finalization safe to retry

The database and object store have separate commit boundaries. Create an upload record first with its owner, allocated key, limits, expiry, and expected state. After upload, validate the actual stored object before allowing it to become available.

The browser's completion message is an assertion to verify. Inspect object identity, byte size, and relevant metadata or checksums. A filename or declared MIME type cannot establish that the content is safe. Image decoding, file-type validation, malware checks where appropriate, and resource limits belong in the content-processing path. [OWASP file upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)

Preserve the exact bytes that were approved. With a reusable upload capability, a caller could overwrite the upload after validation. Bind the approved record to an immutable object version, or promote validated bytes into a server-controlled final key that the upload capability cannot modify. Downloads must reference that approved identity.

Use conditional state transitions so duplicate finalize requests converge on the same result. Reconcile abandoned intents, unreferenced objects, and validation failures through a defined cleanup policy.

## Split large uploads into recoverable parts

Multipart upload separates a file into parts. The application initiates an upload, the client uploads numbered parts, and completion assembles the accepted part list into an object. Failed parts can be retried individually. Parts can upload concurrently within a bounded budget. [S3 multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)

The upload session needs durable identity, owner checks, expected key, and a resumable record of acknowledged parts. On resumption, reconcile against provider state and verify the selected local file still matches the intended upload.

Part size affects memory, retry cost, request count, and provider limits. Choose it from the maximum object size, supported part count, and bandwidth characteristics. Bound simultaneous parts because five uploads each launching many parts can collectively exceed client or service capacity.

Use documented checksum support for integrity. An object's ETag is not a universal whole-file MD5 checksum, particularly across multipart and encryption modes. Preserve the required part identifiers for completion and use the chosen checksum algorithm consistently. [S3 object integrity checks](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html)

Abandoned multipart parts can continue incurring storage charges. Configure lifecycle cleanup for incomplete uploads and reconcile it with the application's expiry policy. A multipart cleanup rule and cleanup of completed orphan objects address different states. [Aborting incomplete multipart uploads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/abort-mpu.html)

## Deliver downloads according to access needs

Public versioned covers can use a CDN. Private receipts and exports need a policy that verifies entitlement before granting a scoped download capability. A private origin behind a CDN can use the CDN's own access controls.

Cache keys and authorization must work together. Changing signature parameters can fragment a cache when those parameters participate in the key. Excluding authorization parameters without enforcing access at the edge can expose private content. Check the CDN's documented signed-URL or signed-cookie behavior. [CloudFront private content](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html)

HTTP range requests let a client request part of a representation, which supports seeking and resumable downloads when the serving system provides the required behavior. Successful partial responses use `206` with range metadata, while an unsatisfiable range can produce `416`. Resume against the same representation, using validators and `If-Range` where appropriate. [HTTP range requests](https://www.rfc-editor.org/rfc/rfc9110.html#section-14)

Video delivery may also use prepared segments and manifests such as HLS or DASH. Object storage holds those artifacts while encoding and delivery systems manage the media workflow.

## Budget lifecycle recovery and cost

Estimate stored bytes, retained versions, operations, processing, and outgoing transfer. A popular large download can cost more in delivery than the underlying stored file. Measure real usage before choosing part sizes, cache policy, and retention periods.

Choose storage class, redundancy, backup, version retention, and deletion controls for the data's requirements. Durability against component failures provides a different guarantee from recovery after an authorized deletion or application mistake.

Exercise interrupted parts, duplicate completion, unauthorized finalization, post-validation overwrite attempts, expired URLs, content rejection, cleanup, and private download access. The bookstore then has a file workflow whose success means that authorized, approved bytes are available under a stable identity.

## Lesson connection

This article combines both object-storage lessons into the roadmap's large-file entry. Keys, direct uploads, finalization, multipart transfer, downloads, ranges, and lifecycle costs develop those lessons. The bookstore approval and recovery model extends the material. [Object Storage Part 1](https://www.youtube.com/watch?v=Ie0TjKI9cDI), [Part 2](https://www.youtube.com/watch?v=iWrVCxexUWY)

[Previous — Concurrency and Parallelism](24-concurrency-and-parallelism.md) · [Series index](README.md) · [Next — Real-Time Backend Systems](26-real-time-backend-systems.md)
