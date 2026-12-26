# Export function options

Parameters of the platform C functions. Named functions are listed in [functions.md](functions.md). The JSON inside `ix_face_execute`, `ix_face_session_push`, and `ix_face_session_poll` uses [the request option list](../endpoints/request-options.yaml).

## ix_face_abi_version

| Option | Required | Values |
|---|---|---|
| none | | Returns `uint32`. Major 1 is `65536` for minor 0 |

## ix_face_create

The function arguments:

| Option | Required | Type |
|---|---|---|
| config | yes | `const ix_face_request *` |
| ctx | yes | `ix_face_ctx **`. Set null by the caller. Owned on success |
| out | yes | `ix_face_result **`. Open result, released by the caller |

`config` JSON keys. These stay on the host. An HTTP request cannot set them.

| Option | Required | Values |
|---|---|---|
| pipeline | yes | A pipeline id from [pipelines/server.yaml](../pipelines/server.yaml) or [pipelines/mobile.yaml](../pipelines/mobile.yaml) |
| modelRoot | yes | Server directory or the app resource bundle `identixia/models` |
| licenseRef | yes | Host credential name, such as `host-default` |
| threads | no | Integer from 1 to 64, default `2`. Inference threads for each model: the CPU threads of one operation on servers and desktops, and the interpreter and XNNPACK threads on Android, iOS, and WASM. The value applies to every context in the process and is read when a model is first loaded. On WASM `scalar` and `simd` it is always `1` |
| device | no | `cpu` for this contract. An accelerator is a separate build |

`config` uses the request struct with `part_count` 0.

## ix_face_execute

| Option | Required | Type |
|---|---|---|
| ctx | yes | Open context |
| req | yes | `const ix_face_request *` |
| out | yes | `ix_face_result **` |

`req` members:

| Option | Required | Type |
|---|---|---|
| struct_size | yes | `sizeof(ix_face_request)` |
| json | yes | UTF-8 request from the endpoint option list |
| parts | no | Array of named byte spans. Null only when `part_count` is 0 |
| part_count | yes | Count of parts. `0` is valid |

## ix_face_session_push

Same arguments as `ix_face_execute`.

| Option | Required | Values |
|---|---|---|
| json.operation | yes | `submitFrame` |
| pipeline | yes | `mobile.capture.v1` on mobile, any open pipeline on the server |
| input.sessionId | no | Left out, the only open session |
| input.frame.frameSequence | no | Defaults to the previous frame plus one |
| input.frame.timestampMs | no | Copied into the frame event |

## ix_face_session_poll

Same arguments as `ix_face_execute`.

| Option | Required | Values |
|---|---|---|
| json.operation | yes | `readSessionEvents` |
| pipeline | yes | `mobile.capture.v1` on mobile, any open pipeline on the server |
| input.afterEventSequence | no | Return events after this one. Defaults to the last event already read |
| input.limit | no | Page size, 1 to 256, default 64 |

## ix_face_result_json

| Option | Required | Type |
|---|---|---|
| out | yes | Result from create, execute, push, or poll |

Returns borrowed UTF-8 bytes and length. Copy them before release.

## ix_face_result_part_count

| Option | Required | Type |
|---|---|---|
| out | yes | Result handle |

Returns the number of output byte parts.

## ix_face_result_part

| Option | Required | Type |
|---|---|---|
| out | yes | Result handle |
| index | yes | Zero-based, from 0 through count minus 1 |
| part | yes | `ix_face_part *` filled with borrowed name and data |

## ix_face_result_release

| Option | Required | Type |
|---|---|---|
| out | no | Result handle. Null is safe |

## ix_face_destroy

| Option | Required | Type |
|---|---|---|
| ctx | no | Context handle. Null is safe |

Call this after in-flight executes have returned. On mobile, stop the camera first.
