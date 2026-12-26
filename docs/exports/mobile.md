# Mobile exports

The device library uses the same platform functions and the same request struct as [server.md](server.md), and the same named functions as [functions.md](functions.md). `ix_face_abi_version` returns `65536` for ABI 1.0. This release does not include the mobile library. The calls below are the mobile contract.

| Function | Mobile rule |
|---|---|
| `ix_face_abi_version` | Compare the major half before `ix_face_create` |
| `ix_face_create` | `pipeline` is an id from [pipelines/mobile.yaml](../pipelines/mobile.yaml). The model root is the app resource bundle |
| `ix_face_execute` | Reject an operation that the open pipeline does not list in [endpoints/mobile.yaml](../endpoints/mobile.yaml) |
| `ix_face_session_push` | `submitFrame` only, and only for `mobile.capture.v1` |
| `ix_face_session_poll` | `readSessionEvents` only, and only for `mobile.capture.v1` |
| `ix_face_result_json` | Borrowed UTF-8. Copy it before release |
| `ix_face_result_part_count` | Count of output byte parts, such as a crop |
| `ix_face_result_part` | Borrowed name and bytes, valid until release |
| `ix_face_result_release` | Release every result, including an error result |
| `ix_face_destroy` | Stop capture, then destroy the context |

Swift, Objective-C, Kotlin, and Java call this ABI through one bridge. Flutter, React Native, Cordova, Ionic, and MAUI call that bridge. They do not declare a second native API.

A remote call does not use these exports. It uses the server HTTP client and [endpoints/server.yaml](../endpoints/server.yaml). The parameter list is [options.md](options.md). On-device request examples are the `cases` in [endpoints/mobile.yaml](../endpoints/mobile.yaml).

The platform functions are the same calls as [server.md](server.md). These are the mobile cases. Named functions take packed RGB and write the same envelope.

## ix_face_abi_version

```c
uint32_t abi = ix_face_abi_version();
if ((abi >> 16) != 1) return 1;   /* 1.0 is 65536 */
```

## ix_face_create

Open one pipeline. The model root is the app resource bundle. A second pipeline is a second context.

```c
/* mobile.inspect.v1 */
const char *local =
    "{\"pipeline\":\"mobile.inspect.v1\",\"modelRoot\":\"identixia/models\","
    "\"licenseRef\":\"host-default\",\"threads\":2,\"device\":\"cpu\"}";

/* mobile.pad.v1 — detectPresentationAttack score only */
const char *pad =
    "{\"pipeline\":\"mobile.pad.v1\",\"modelRoot\":\"identixia/models\","
    "\"licenseRef\":\"host-default\"}";

/* mobile.capture.v1 — capture session */
const char *track =
    "{\"pipeline\":\"mobile.capture.v1\",\"modelRoot\":\"identixia/models\","
    "\"licenseRef\":\"host-default\"}";
```

Pass one of those JSON strings as `ix_face_request.json`, set `struct_size`, and call `ix_face_create`. Release the open result before the first execute.

## ix_face_execute

```c
/* mobile.inspect.v1 */
/* {"schema":"ix.face/1","operation":"detectFaces",
    "input":{"image":{"part":"photo"}},"fields":["faces.boundingBox"]} */
st = ix_face_execute(ctx, &req, &out);

/* mobile.pad.v1. fields decision is unsupported. */
/* {"schema":"ix.face/1","operation":"detectPresentationAttack",
    "input":{"subject":{"image":{"part":"photo"}}},"fields":["score"]} */
st = ix_face_execute(pad_ctx, &pad_req, &out);
```

`verifyFace` and `compareFaces` on `mobile.verify.v1` use `mobile.v5` templates (256 values). A `server3` template in the same call returns `template_incompatible`.

## ix_face_session_push

`submitFrame` on `mobile.capture.v1` only.

```c
st = ix_face_session_push(track_ctx, &frame_req, &out);
```

## ix_face_session_poll

`readSessionEvents` on `mobile.capture.v1` only.

```c
st = ix_face_session_poll(track_ctx, &poll_req, &out);
```

## ix_face_result_json

```c
ix_face_bytes body = ix_face_result_json(out);
/* copy body.ptr[0..body.len) before release */
```

## ix_face_result_part_count

```c
size_t n = ix_face_result_part_count(out);
```

## ix_face_result_part

```c
ix_face_part part;
if (n > 0 && ix_face_result_part(out, 0, &part) == 0) {
    /* borrowed name and bytes */
}
```

## ix_face_result_release

```c
ix_face_result_release(out);    /* also release error results */
```

## ix_face_destroy

```c
/* stop the camera first */
ix_face_destroy(ctx);
```
