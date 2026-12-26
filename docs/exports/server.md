# Server exports

Platform ABI. The same library also exports the named functions in [functions.md](functions.md). Major 1 is the high 16 bits of `ix_face_abi_version`. The value for minor 0 is `65536`.

A context is opaque and process-local. The caller keeps request bytes until the call returns. The caller copies result bytes, then calls `ix_face_result_release`. Null release and destroy are safe. Status `0` includes an empty detection and a failed match. A negative status is a technical failure.

| Function | Arguments | Returns |
|---|---|---|
| `ix_face_abi_version` | void | `uint32` |
| `ix_face_create` | `const ix_face_request *config, ix_face_ctx **ctx, ix_face_result **out` | `int32`. Success owns one context and one open result |
| `ix_face_execute` | `ix_face_ctx *ctx, const ix_face_request *req, ix_face_result **out` | `int32` and one owned result |
| `ix_face_session_push` | same as execute | `submitFrame` only |
| `ix_face_session_poll` | same as execute | `readSessionEvents` only |
| `ix_face_result_json` | `const ix_face_result *out` | borrowed UTF-8 bytes and length |
| `ix_face_result_part_count` | `const ix_face_result *out` | `size_t` |
| `ix_face_result_part` | `const ix_face_result *out, size_t index, ix_face_part *part` | `int32`. Invalid index returns negative and clears the part |
| `ix_face_result_release` | `ix_face_result *out` | void |
| `ix_face_destroy` | `ix_face_ctx *ctx` | void. Stops the worker, then frees the context |

```c
typedef struct { const uint8_t *ptr; size_t len; } ix_face_bytes;
typedef struct { ix_face_bytes name, data; } ix_face_part;
typedef struct {
    uint32_t struct_size;
    ix_face_bytes json;
    const ix_face_part *parts;
    size_t part_count;
} ix_face_request;
```

Set `struct_size` to `sizeof(ix_face_request)` before the call. Reject a smaller prefix. A null `parts` pointer is valid only when `part_count` is 0.

`ix_face_create` takes local OpenConfig JSON. `licenseRef` and the model root come from the host. They are not fields of an HTTP request.

```json
{"pipeline":"face.onboard.method3.v1","modelRoot":"/opt/identixia/facesdk/models","licenseRef":"host-default","threads":2,"device":"cpu"}
```

Each language wrapper adds `open`, `execute(request, parts)`, `close`, and one typed method per operation in [endpoints/server.yaml](../endpoints/server.yaml). `submitFrame` uses `ix_face_session_push`. `readSessionEvents` uses `ix_face_session_poll`. Calls on one context may run together up to the advertised limit. One producer owns each session. Gallery changes are serialized. Stop new submissions and wait for in-flight calls before `ix_face_destroy`.

The parameter list for each function is [options.md](options.md). Typed request and response examples for every operation are the `cases` on that operation. The snippets below are the C calls those methods compile down to. They are one sequence. Each function is the step named in its heading.

## ix_face_abi_version

```c
uint32_t abi = ix_face_abi_version();
if ((abi >> 16) != 1) return 1;          /* need ABI major 1 */
/* abi == 65536 for 1.0 */
```

## ix_face_create

The service opens one context per product in the tier. `face.onboard.method3.v1` is the KYC product. `face.identity.method3.v1` is 1:1, 1:N, and enrollment. `face.analyze.v1` is inspection. `face.liveness.v1` is passive liveness, and five-frame `assessLiveness` opens `face.liveness.temporal.v1`. Pipeline ids are in [pipelines/server.yaml](../pipelines/server.yaml). The process that listens is [frameworks/server.md](../frameworks/server.md). The server library accepts server pipelines only.

```c
const char *open_json =
    "{\"pipeline\":\"face.onboard.method3.v1\","
    "\"modelRoot\":\"/opt/identixia/facesdk/models\","
    "\"licenseRef\":\"host-default\",\"threads\":2,\"device\":\"cpu\"}";
ix_face_request open_req;
memset(&open_req, 0, sizeof open_req);
open_req.struct_size = sizeof open_req;
open_req.json.ptr = (const uint8_t *)open_json;
open_req.json.len = strlen(open_json);

ix_face_ctx *ctx = NULL;
ix_face_result *opened = NULL;
int32_t st = ix_face_create(&open_req, &ctx, &opened);
```

On success `st` is 0, `ctx` is owned, and `opened` is the open result. Read it with `ix_face_result_json`, then release it. On failure `ctx` is null.

## ix_face_execute

Detection with one binary part. The same JSON is `sdk.detectFaces` and `POST /api/face/v1/faces/detect`.

```c
const char *req_json =
    "{\"schema\":\"ix.face/1\",\"operation\":\"detectFaces\","
    "\"input\":{\"image\":{\"part\":\"photo\"}},"
    "\"fields\":[\"faces.boundingBox\"]}";
ix_face_part in_part;
in_part.name.ptr = (const uint8_t *)"photo";
in_part.name.len = 5;
in_part.data.ptr = photo;
in_part.data.len = photo_len;

ix_face_request req;
memset(&req, 0, sizeof req);
req.struct_size = sizeof req;
req.json.ptr = (const uint8_t *)req_json;
req.json.len = strlen(req_json);
req.parts = &in_part;
req.part_count = 1;

ix_face_result *out = NULL;
st = ix_face_execute(ctx, &req, &out);
```

`st == 0` includes an empty face list. A negative `st` is a technical failure, and `out` may still hold the error JSON.

## ix_face_session_push

Only `submitFrame`. On the server library the session comes from `startSession` through `ix_face_execute`, and the result lists each face with `trackId` and the session's `eventFields`.

```c
const char *push_json =
    "{\"schema\":\"ix.face/1\",\"operation\":\"submitFrame\","
    "\"input\":{\"sessionId\":\"sess-1\",\"frame\":"
    "{\"frameSequence\":1,\"timestampMs\":0,\"image\":{\"part\":\"photo\"}}}}";
/* fill req the same way as execute, then: */
st = ix_face_session_push(ctx, &req, &out);
```

## ix_face_session_poll

Only `readSessionEvents`. Events are `trackStarted`, `frame`, `trackEnded`, and `sessionFinished`, each with `eventSequence`.

```c
const char *poll_json =
    "{\"schema\":\"ix.face/1\",\"operation\":\"readSessionEvents\","
    "\"input\":{\"sessionId\":\"sess-1\",\"afterEventSequence\":0,"
    "\"limit\":8}}";
st = ix_face_session_poll(ctx, &req, &out);
```

## ix_face_result_json

```c
ix_face_bytes body = ix_face_result_json(out);
/* body.ptr is borrowed UTF-8 of length body.len. Copy it before release. */
```

## ix_face_result_part_count

```c
size_t n = ix_face_result_part_count(out);
```

`cropFace` is the call that returns a binary part. Detection with boxes only returns `n == 0`.

## ix_face_result_part

```c
for (size_t i = 0; i < n; i++) {
    ix_face_part part;
    if (ix_face_result_part(out, i, &part) != 0) break;
    /* part.name and part.data are borrowed until ix_face_result_release */
}
```

An index past `n` returns a negative status and clears `part`.

## ix_face_result_release

```c
ix_face_result_release(out);
ix_face_result_release(opened);
ix_face_result_release(NULL);   /* safe */
```

Release every result, including an error result.

## ix_face_destroy

```c
ix_face_destroy(ctx);
ix_face_destroy(NULL);          /* safe */
```

Stop new `submitFrame` calls and wait for in-flight executes before destroy.
