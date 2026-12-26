# Deployment and tuning

## HTTP service settings

| Variable | Meaning | Default |
|---|---|---|
| `IDENTIXIA_LIBRARY` | Path of the server library for this platform | the macOS arm64 library in the SDK |
| `FACE_MODEL_ROOT` | Folder with the `.ixm` models, `catalog.json`, and `catalog.sig` | `models/` in the SDK |
| `FACE_GRANT` | Wrapped model grant issued with the license | `grant.json` next to the SDK |
| `FACE_LICENSE` | License key file | `license.txt` next to the SDK |
| `FACE_TOKEN` | Bearer token clients must send. The service refuses to start without it | none |
| `FACE_THREADS` | Inference threads per request, 1 to 64 | 2 |
| `FACE_API_PORT` | API port | 9470 |
| `FACE_HEALTH_PORT` | `/livez` and `/readyz` port | 9471 |
| `FACE_DETECTION_METHOD` | Detection method 1 to 3 | 1 |
| `FACE_RECOGNITION_METHOD` | Recognition method 1, 2, or 3 | 3 |

The evaluation products read the same settings from `config.yaml` (`runtime.threads`, `server.token`, `server.port`, `models.path`, `methods.detection`, `methods.recognition`). [Choosing a method](methods.md) compares the accuracy, speed, and memory of every method.

## Sizing

A process runs one request at a time and each request uses `threads` cores. Plan processes, not threads, for throughput:

| Goal | Setting |
|---|---|
| Lowest time per request | One process with 4 threads (recognition gains 1.9× over 2 threads; 8 threads adds about 15% more) |
| Most requests per second | Processes × threads = number of performance cores, with 2 to 4 threads each |
| Liveness or detection only | 2 threads per process; these models do not gain from more |

Worked example from the [Performance report](performance.md), Mac with 6 performance cores and recognition method 3: comparing two photos takes 745 ms at 4 threads, so one process verifies about 1.3 pairs per second. With 6 cores, run either one 4-thread process (lowest latency) or three 2-thread processes for more pairs per second. Check memory: a method 3 process peaks at 3.5 GB on Linux. With recognition method 2, the same pair takes 109 ms and a process needs about 0.3 GB, so one 8-vCPU server handles about 7 times the volume.

The performance report's [sizing guidance](performance.md#sizing-guidance) gives expected times and throughput for popular cloud servers (AWS, Azure, Google Cloud instance classes), PCs, and phones.

Put the processes behind a load balancer (nginx, HAProxy, a Kubernetes Service) and route by least connections.

## Startup

Each operation's models load on first use; the recognition model takes 5 to 22 seconds depending on disk. Load them before traffic arrives:

1. The service answers `/livez` and `/readyz` once the library is open and the license is accepted; a refused license stops the service at startup.
2. Send one request per operation you serve before adding the process to the load balancer (or call `warmUp` when you embed the library).
3. Start processes one after another so their loading peaks do not overlap.

## Containers

```dockerfile
FROM python:3.12-slim
COPY identixia-facesdk-2.0.0 /opt/identixia
ENV IDENTIXIA_LIBRARY=/opt/identixia/lib/linux-x86_64/libidentixia_face.so \
    FACE_MODEL_ROOT=/opt/identixia/models FACE_THREADS=2
EXPOSE 9470 9471
CMD ["python3", "/opt/identixia/service/face_service.py"]
```

```sh
docker run -d -p 9470:9470 -p 9471:9471 \
  -v /etc/machine-id:/etc/machine-id:ro \
  -v /srv/identixia/license.txt:/opt/identixia/license.txt:ro \
  -e FACE_LICENSE=/opt/identixia/license.txt -e FACE_GRANT=/opt/identixia/grant.json \
  -e FACE_TOKEN=... your-image
```

- Mount the host's `/etc/machine-id` read-only. Without it the container has no machine id and no key activates (`no_machine_id`).
- The key must allow containers. For `maxInstances` to count all containers on the host, add `--ipc=host` so they share `/dev/shm`.
- Kubernetes: mount the node's `/etc/machine-id` with a `hostPath` volume and pin the service to licensed nodes; each node needs its own key.
- Use a glibc image (Debian or Ubuntu); Alpine is not supported.

## Security

- Always set `FACE_TOKEN` and serve the API over TLS behind your gateway. The token is not the license key.
- Keep `license.txt`, `grant.json`, and the models readable only by the service user.
- Images and templates are biometric data. The SDK keeps nothing after a request except galleries and sessions you create. Log request ids, not images.
- `liveness.secret` (or `IDENTIXIA_LIVENESS_SECRET`) signs active liveness results. Use 32 or more random characters, the same on every instance.

## Monitoring

| Signal | Source |
|---|---|
| Up | `GET /livez` returns 200 |
| Ready | `GET /readyz` returns 200 once the library is open and licensed |
| License | `getLicenseStatus().daysRemaining`; alert at 30 days |
| Errors | Count responses with a negative `metadata.status`, by `error.code` |
| Latency | Time per operation; compare with your benchmark |
| Memory | Process memory; restart a process that grows past twice its steady size |

## Upgrading

1. Read the release notes for score or threshold changes.
2. Install the new SDK and models side by side with the old one.
3. If the recognition model changed (`metadata.release` and the template `formatId`), re-extract gallery templates from the stored photos.
4. Switch traffic, then remove the old version.
