# Licensing

The license check runs offline inside the SDK. A key is bound to where it may run, and the SDK refuses to work until a matching key is active. The full format is in [../license.md](../license.md).

## What a key is bound to

| Where the SDK runs | Bound to | Request a key with |
|---|---|---|
| Linux, Windows, macOS server or desktop | The machine's hardware or OS id, hashed | The `IXMC2.` code from `getMachineCode` |
| Docker or another Linux container | The host's machine id, mounted read-only into the container | The code from inside the container (see below) |
| Android app | The app's package name (`applicationId`) | The package names, up to five |
| iOS or macOS app | The app's bundle identifier | The bundle ids, up to five |
| Browser (WebAssembly) | The page's host name | The domains, up to five; `*.example.com` covers every subdomain but not `example.com` itself |

Phone and browser keys work on any device running that app or site; there is no per-device activation. Desktop and server keys work only on the machine whose code they were issued for.

## Getting a desktop or server key

1. On the target machine, call `getMachineCode` through the library (`sdk.execute(ctx, {"schema":"ix.face/1","operation":"getMachineCode","input":{}})`) or open the License tab of an evaluation product.
2. Send the `IXMC2.` code to Identixia with the product type, the number of processes you will run, and whether the machine is a virtual machine or container.
3. Install the key and the `grant.json` issued with it: call `activateLicense` with the key, or save `license.txt` and `grant.json` next to the SDK (the HTTP service reads `FACE_LICENSE` and `FACE_GRANT`). The grant opens only on the machine, app, or domain named in that license.

The machine code holds only a SHA-256 fingerprint of the machine id; the id itself never leaves the machine. Where the id comes from:

| OS | Id |
|---|---|
| macOS | Hardware UUID |
| Windows | `MachineGuid` in the registry |
| Linux | `/etc/machine-id`, else `/var/lib/dbus/machine-id`, else the board UUID (root only) |

A machine without a usable id (for example a container image with an empty `/etc/machine-id`) gets no fingerprint, and no key activates on it (`no_machine_id`). Such machines cannot share a key by accident.

## Containers

Mount the host's machine id read-only so every container on the host has the same code:

```sh
docker run -v /etc/machine-id:/etc/machine-id:ro ... your-image
```

Request a key that allows containers (`allowDocker`, or `DOCKER` in its platforms). Without that permission a key for the host is refused inside a container (`docker_denied`). Keys for virtual machines need `allowVM`; otherwise a key is refused in a VM (`vm_denied`), because a cloned VM keeps its id.

`maxInstances` limits how many SDK processes hold the key at once on one machine. Containers count against the same limit only when they share `/dev/shm` (`--ipc=host`); otherwise each container counts its own.

## License status

`getLicenseStatus` returns `active`, `tier`, `licenseId`, `customer`, `issuedAt`, `expiry`, `daysRemaining`, the bindings (`boundTo`), and `permissions`:

| Field | Contents |
|---|---|
| `permissions.features` | What the key allows: `detection`, `landmarks`, `headPose`, `quality`, `bestShot`, `eyesOpen`, `smile`, `attributes`, `demographics`, `tracking`, `reidentification`, `templates`, `verification`, `identification`, `gallery`, `passiveLiveness`, `activeLiveness`, `deepfake` |
| `permissions.operations` | The operations this key lets this SDK run |
| `permissions.deniedOperations` | The operations this SDK has but the key refuses |

The License page of every evaluation product shows the features as chips and the allowed and denied operations.

Without an active license it returns `active: false` and a `reason`:

| Reason | Meaning | Fix |
|---|---|---|
| `not_activated` | No key installed | Install your key |
| `malformed` | The text is not a key (often a copy-paste cut) | Copy the whole key on one line |
| `license_version` | An `IX1.` key from SDK 1.x | Ask for a 2.0 key |
| `invalid_signature` | The key was changed after it was issued | Use the key exactly as issued |
| `no_machine_id` | This machine has no usable id | Give it an id (`systemd-machine-id-setup`, or mount the host's) |
| `no_app_id` | The app has no package name or bundle id | Run inside a packaged app |
| `no_domain` | The page has no host name (a `file:` page) | Serve the page over HTTP(S) |
| `wrong_device` | The key is for another machine | Request a key with this machine's code |
| `wrong_app` | The key is for another package name or bundle id | Request a key with this app's id |
| `wrong_domain` | The key is for another site | Request a key with this domain |
| `platform_denied` | The key is for another platform (a phone key on a server, a web key in an app, ...) | Use the key issued for this platform |
| `docker_denied` | A container, and the key does not allow containers | Request a key with container rights |
| `vm_denied` | A virtual machine, and the key does not allow VMs | Request a key with VM rights |
| `sdk_not_licensed` | The key does not include the Face SDK | Request a Face SDK key |
| `clock_rollback` | The device date is more than a day before the issue date | Correct the clock |
| `expired` | The expiry date has passed | Renew |
| `grant_locked` | `grant.json` was not issued for this machine, app id, or domain | Install the `grant.json` that came with this key |
| `instance_limit` | `maxInstances` processes already hold the key | Stop a process or raise the limit |

A refused key never replaces an active one. When the expiry date passes while the SDK is running, the license turns inactive with `expired`, and every operation except licensing calls fails with `not_licensed`.

## Tiers

| Tier | Features | Product type |
|---|---|---|
| `recognition` | Detection, landmarks, pose, quality, eyes open, smile, attributes, demographics and age, templates, comparison, verification, galleries, tracking with re-identification | Recognition |
| `liveness` | Detection, landmarks, pose, quality, eyes open, smile, presentation attack, deepfake, multi-frame and active liveness | Liveness |
| `recognition+liveness`, `full` | Everything | Full |

## Security notes

- Keys are signed with Ed25519. The library holds only the public key, so nothing extracted from a shipped app or library can produce or alter a key.
- The browser check runs in the visitor's browser. It stops another site from using your key as shipped, but code running on a visitor's machine can always be modified. Keep decisions that matter (account opening, payments) on a licensed server, for example with the server-verified active liveness flow, whose signed result your backend checks.
- An app key is bound to the package name or bundle id. Store signing and platform app attestation (Play Integrity, App Attest) protect against a repackaged copy using the same id.
