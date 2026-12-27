# Model encryption

Format `ixm-envelope/2`. Size policy `adaptive-zstd-v1`. One file is one model, matcher, or lookup table. A pipeline names the files it loads. Encryption stays on each file.

## File

All integers are unsigned big-endian. Each artifact has a new random 256-bit data key. The key is not stored in the file. For record `i`, the 12-byte nonce is an 8-byte random prefix plus `uint32(i)`. Record 0 is the descriptor. Data records are `1..N`.

| Piece | Bytes | Contents |
|---|---:|---|
| Header | 64 | ASCII `IXFS`, version 2, suite 1, codec policy 1, reserved 0, 8-byte nonce prefix, SHA-256 of the artifact id, 16 zero bytes |
| Descriptor | 80 | AES-256-GCM of 64 plaintext bytes plus a 16-byte tag. Plaintext is size `P` (8), block size (4), block count `N` (4), SHA-256 of the prepared bytes (32), 16 zero bytes |
| Data record | 21 + L | Public length `L` (4), then AES-256-GCM of one mode byte plus `L` encoded bytes, plus a 16-byte tag |

Associated data is the header, then `uint32(i)`, and for a data record the four length bytes as well. Block size is 4 MiB. `N` is `ceil(P / 4 MiB)`. `P` is from 1 byte through 2 GiB. File size is `T = 144 + 21×N + sum(encoded lengths)`. Mode 0 stores the block unchanged, so its length equals the block. Modes 1, 2, and 4 are one dictionary-free Zstandard frame that restores exactly that block. Unknown modes are rejected.

Each block is stored as the shortest of these lossless forms. Mode 0 is the raw block. Mode 1 is one Zstandard frame. Mode 2 groups even bytes, then odd bytes, then compresses. Mode 4 groups bytes by `offset mod 4` in order 0, 1, 2, 3, then compresses. Zstandard is level 5, one thread, no dictionary. A changed tag is rejected. The restored SHA-256 must match the descriptor before the runtime loads the model.

## Names

`<group>/<group>-<edition><n>.ixm`, lowercase. The group is the task (`detection`, `landmarks`, `alignment`, `recognition`, `attributes`, `quality`, `eyes`, `age`, `deepfake`, `liveness`), the edition is `m` for on-device models and `s` for server models, and `n` numbers the files of a group. The server 512-d recognition extractor is `recognition/recognition-s3.ixm`; the mobile extractor is `recognition/recognition-m2.ixm`. The artifact id is the path without `.ixm`, then `@` and the release, such as `recognition/recognition-s3@2.0.0`. A new byte sequence gets a new artifact id.

## Layout

```text
models/
  catalog.ixm
  detection/detection-s1.ixm
  recognition/recognition-s3.ixm
  recognition/recognition-s6.ixm
  recognition/recognition-s9.ixm
```

Nothing else is in the folder: no plain catalog, signature, or configuration file. `catalog.ixm` is an `ixm-envelope/2` file with artifact id `catalog`, sealed with the catalog key, and lists the model files of this folder. Each entry has `modelId`, `artifactId`, `kind`, `path`, `ciphertextSha256`, `encryptionFormat` `ixm-envelope/2`, `sizePolicy` `adaptive-zstd-v1`, `sealedBytes`, and `keyId`. The grant that travels with the license carries the catalog key and maps each `keyId` to its data key, so the catalog and the models open only on the licensed device, app, or domain. The authentication tag of the envelope takes the place of a catalog signature. Decrypting a file does not authorize its use.

The readable catalog stays with Identixia's release build and license generator. Pipeline settings such as crops and score fusion are compiled into the library.

Measured sealed sizes: server 512-d extractor 1,180,928,949 bytes from 1,382,770,009; mobile recognition extractor 3,529,020 bytes from 4,158,752. Ship the files named by the installed pipelines. The older grouped AES-GCM-SIV packs are a different format and are rejected. HTTP clients and browser packages contain no `.ixm` files.
