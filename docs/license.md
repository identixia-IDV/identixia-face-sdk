# License

Wire format version 2. Strings are ASCII. The license key and the model data keys are different secrets. One token can license the Face SDK, the Document SDK, or both.

## Machine code

`getMachineCode` returns `IXMC2.` plus base64url JSON.

Desktop and server:

```json
{"v":2,"plat":"MACOS","fp":"<64 hex chars>","docker":0,"vm":0}
```

`plat` is `WINDOWS`, `LINUX`, `MACOS`, or `DOCKER`. `fp` is SHA-256 of `identixia-machine-v2|` plus the platform id below; the raw id is never returned.

| Platform | Id |
|---|---|
| macOS | Hardware UUID (`gethostuuid`) |
| Windows | `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid` |
| Linux | `/etc/machine-id`, then `/var/lib/dbus/machine-id`, then the board UUID `/sys/class/dmi/id/product_uuid` (readable by root only) |
| Docker | The host's machine id mounted read-only with `-v /etc/machine-id:/etc/machine-id:ro`, else the board UUID when the container runs as root |

An id shorter than 16 characters, with fewer than 16 hex digits, made of one repeated digit, or containing `uninitialized` is not usable. `fp` is then empty and no key activates on that machine (`no_machine_id`), so machines without an id never share one fingerprint.

`docker` is 1 inside a Linux container (`/.dockerenv`, `/run/.containerenv`, or a container runtime in `/proc/1/cgroup`), and `plat` is then `DOCKER`. `vm` is 1 when a hypervisor is present: the CPU hypervisor flag or a hypervisor vendor in the firmware tables on Linux and Windows, or `kern.hv_vmm_present` on macOS.

Mobile and browser:

```json
{"v":2,"plat":"ANDROID","ids":["com.example.app"]}
```

`plat` is `ANDROID`, `IOS`, or `WASM`. `ids` holds the running app's package name on Android, its bundle identifier on iOS, or the page's host name in a browser. It is empty when the app has no id (`no_app_id`) or the page has no host name, for example a `file:` page (`no_domain`).

## License token

`IX2.<base64url payload>.<base64url signature>`

The signature is Ed25519 over the ASCII text `IX2.<base64url payload>`. Libraries carry only the public key, so nothing in a shipped library can issue or change a key.

```json
{
  "v": 2,
  "licenseId": "IX-20261217-4F2A9C1E",
  "customer": "Example Customer",
  "issuedAt": "2026-12-17",
  "expiry": "2030-12-31",
  "target": {"plat": "LINUX", "fp": "<64 hex chars>"},
  "sdks": ["face", "document"],
  "platforms": ["LINUX", "DOCKER"],
  "allowVM": false,
  "allowDocker": true,
  "maxInstances": 2,
  "perms": "<base64url bitset>",
  "tier": "full",
  "document": {
    "level": 2,
    "types": ["ID_CARD", "PASSPORT", "DRIVING_LICENSE"],
    "permissions": ["Doc.Common.Locate", "Doc.Common.DocumentType", "Doc.Recognition.OCR", "Doc.Recognition.MRZ", "Doc.Authenticity.Verify", "Doc.Quality.Glare"]
  }
}
```

An app key has `"target": {"plat": "ANDROID", "ids": ["com.example.app"]}`; a web key has `"target": {"plat": "WASM", "ids": ["example.com", "*.example.com"]}`.

| Field | Meaning |
|---|---|
| `issuedAt` | `YYYY-MM-DD`. A device clock more than one day before it is refused |
| `expiry` | `YYYY-MM-DD`, or `PERPETUAL`. Never earlier than `issuedAt` |
| `target` | Desktop and server: the platform and `fp` from the machine code. Apps: one to five package names or bundle ids. Web: one to five host names; `*.example.com` covers every subdomain but not `example.com` itself |
| `sdks` | `face`, `document`, or both. Read as `["face"]` when absent |
| `platforms` | Desktop and server: where the key may run, from `WINDOWS`, `LINUX`, `MACOS`, `DOCKER`. An app or web key runs only on its own `target.plat` |
| `allowVM` | `true` lets the key run in a virtual machine. Denied when absent |
| `allowDocker` | `true` lets a `LINUX` key run in a container on the same host. Denied when absent, unless `platforms` lists `DOCKER` |
| `maxInstances` | Concurrent SDK processes holding the key on one machine. No limit when absent or 0. Desktop and server only |
| `perms` | Face SDK permissions and document countries, below |
| `tier` | Face SDK tier: `recognition`, `liveness`, `recognition+liveness`, or `full`. Present only with `face` |
| `document` | Document SDK grant, below. Present only with `document` |

`activateLicense` checks, in order:

1. The token starts with `IX2.` (an `IX1.` key is `license_version`), splits into payload and signature, and decodes. Failure is `malformed`.
2. The Ed25519 signature verifies with the public key built into the library. Failure is `invalid_signature`.
3. The payload has `"v": 2`. Failure is `license_version`.
4. Apps and web: the machine code has an id (`no_app_id`, `no_domain`), `target.plat` equals this platform (`platform_denied`), and the id is in `target.ids` (`wrong_app`, `wrong_domain`).
5. Desktop and server: the machine has a usable id (`no_machine_id`), the key is a desktop or server key (`platform_denied`), `target.fp` equals this machine's `fp` (`wrong_device`, compared in constant time), a container is allowed (`docker_denied`), the platform is listed (`platform_denied`; inside an allowed container `LINUX` counts), and a virtual machine is allowed (`vm_denied`).
6. `sdks` contains the SDK that is activating. Failure is `sdk_not_licensed`.
7. The device date is not more than one day before `issuedAt`. Failure is `clock_rollback`.
8. `expiry` is `PERPETUAL`, or the current UTC date is on or before that date. Failure is `expired`.
9. When a model folder is open, `grant.json` opens on this machine, app, or domain and opens the sealed catalog. Failure is `grant_locked`; the models already open stay in use.
10. Desktop and server: fewer than `maxInstances` processes hold the key. Each process locks one slot, `identixia-<licenseId>-<n>.lock` in `/dev/shm` on Linux (else `/tmp`) and `/tmp` on macOS, or a `Global\identixia-<licenseId>-<n>` mutex on Windows. The operating system releases the slot when the process exits. Failure is `instance_limit`.

A failed activation leaves an already active license in place. Activation returns the same result as `getLicenseStatus`, with status `-7` on failure. When the expiry date passes while the SDK is running, the license becomes inactive with reason `expired`.

### What each binding protects against

| Risk | Protection |
|---|---|
| Copying a key to another computer | `fp` differs, `wrong_device` |
| A machine with no id, where every such machine would share a fingerprint | No `fp`, `no_machine_id` |
| Using a desktop key in a phone app or browser, or the reverse | `platform_denied` |
| Using an Android key in another app, or an iOS key in another bundle | `wrong_app` |
| Using a web key on another site | `wrong_domain` |
| Editing the payload, or issuing a key with a secret taken from a library | Ed25519 signature; the library holds no signing secret |
| Turning the clock back to outlive the expiry | `clock_rollback` |
| Cloning a licensed virtual machine or container image | `vm_denied` and `docker_denied` unless the key allows them |
| Running more copies than purchased | `maxInstances` |

Limits that a license file alone cannot close:

- Containers on one host share the host's machine id when it is mounted, so one key covers all of them. Their instance slots are shared only when the containers share `/dev/shm` (`--ipc=host` or a shared volume); otherwise `maxInstances` counts per container.
- A virtual machine clone keeps its id; that is why `allowVM` is denied by default.
- The web check runs in the visitor's browser. It stops another site from using the key as shipped, but a determined attacker who rewrites the WebAssembly can bypass any client-side check. Keep valuable operations on a licensed server when that matters.
- Android and iOS keys bind to the app id. A repackaged app with the same id passes the check; store signing and app attestation cover that case.

## License status

`getLicenseStatus` returns, with an active license:

```json
{"active":true,"tier":"full","recognition":true,"liveness":true,"licenseId":"IX-20261217-4F2A9C1E","customer":"Example Customer","issuedAt":"2026-12-17","expiry":"2030-12-31","daysRemaining":1475,"sdks":["face","document"],"platforms":["LINUX","DOCKER"],"allowVM":false,"allowDocker":true,"maxInstances":2,"document":{"level":2,"levelName":"RECOGNITION_AUTHENTICITY","types":["ID_CARD","PASSPORT","DRIVING_LICENSE"],"permissions":["Doc.Common.Locate","Doc.Common.DocumentType","Doc.Recognition.OCR","Doc.Recognition.MRZ","Doc.Authenticity.Verify","Doc.Quality.Glare"],"countries":"all"}}
```

`daysRemaining` counts whole UTC days to the expiry date and is `null` for `PERPETUAL`. `platforms` is `"any"` when the key has no list. `allowVM`, `allowDocker`, and `maxInstances` are `null` when the key does not set them. `document` is `null` unless `sdks` contains `document`. Its `countries` is `"all"` or a list of codes. Without an active license:

```json
{"active":false,"tier":"none","recognition":false,"liveness":false,"expiry":"2026-11-30","daysRemaining":-17,"reason":"expired"}
```

`reason` is `not_activated`, `malformed`, `license_version`, `invalid_signature`, `no_machine_id`, `no_app_id`, `no_domain`, `wrong_device`, `wrong_app`, `wrong_domain`, `platform_denied`, `docker_denied`, `vm_denied`, `sdk_not_licensed`, `clock_rollback`, `expired`, `grant_locked`, or `instance_limit`. `expiry` and `daysRemaining` are `null` unless the rejected token carried a date.

## Issuing licenses

Identixia issues a key from the `getMachineCode` output of each desktop or server deployment, from the package names or bundle ids of an app, or from the domains of a website. The key states the customer, the issue date, the expiry date or `PERPETUAL`, the licensed SDKs, where the key may run, the Face SDK tier and permissions, and the Document SDK grant. A key that licenses both SDKs is installed once per SDK, and each SDK reads only its own grant. Install it with `activateLicense`, or place it as `license.txt` next to the SDK.

## Face SDK permissions

`perms` is base64url of a fixed 35-byte bitset. Byte 0 bit 0 is the first flag. Unused bits are 0 when issued and ignored when set, so an older SDK can read a newer license.

| Byte | Bits, from bit 0 |
|---|---|
| 0 | Face.Common.Detect, Face.Common.Landmark, Face.Common.Pose, Face.Recognition, Face.Liveness.Standard, Face.Liveness.Deepfake, Face.Liveness.Active, Face.ImageQuality |
| 1 | Face.Attribute.AgeEstimate, Face.Attribute.AgeVerify, Face.Attribute.Emotion, Face.Attribute.Eye, Face.Attribute.Mouth, Face.Attribute.Other, then two reserved bits |
| 2–3 | Reserved |
| 4–34 | Document countries, 244 bits from byte 4 bit 0, then four reserved bits |

The Face SDK authorizes by `tier`. `recognition` allows identity, age, and attributes. `liveness` allows presentation attack, deepfake, and multi-frame liveness. `recognition+liveness` and `full` allow both. Detection and landmarks run once any of those tiers is active. `Face.Attribute.AgeVerify` is not a commercial operation in this release. Model-key grants are checked separately when an `.ixm` file is opened. A valid license does not decrypt a model whose `keyId` was not granted.

## Document SDK grant

`document.level` sets what the Document SDK may do. Permissions outside the level are refused at issuance.

| Level | Name | Allows |
|---|---|---|
| 0 | `RECOGNITION_ONLY` | Common, Recognition, Quality, Settings |
| 1 | `AUTHENTICITY_ONLY` | Common, Authenticity, Quality, Settings |
| 2 | `RECOGNITION_AUTHENTICITY` | Every group |

`document.types` limits the document types: `ID_CARD` (ID card), `PASSPORT` (Passport), `DRIVING_LICENSE` (Driving license), `RESIDENCE_PERMIT` (Residence permit), `VISA` (Visa), `OTHER` (Other documents).

`document.permissions` names each granted feature:

| Group | Permissions |
|---|---|
| Common | `Doc.Common.Locate` (Locate document); `Doc.Common.DocumentType` (Document type); `Doc.Common.CropDeskew` (Crop and deskew); `Doc.Common.Orientation` (Orientation); `Doc.Common.Sides` (Front and back sides) |
| Recognition | `Doc.Recognition.OCR` (OCR (visual zone)); `Doc.Recognition.MRZ` (MRZ); `Doc.Recognition.Barcode.PDF417` (Barcode PDF417); `Doc.Recognition.Barcode.QR` (Barcode QR); `Doc.Recognition.Barcode.1D` (Barcode 1D); `Doc.Recognition.RFID.Read` (RFID chip read); `Doc.Recognition.RFID.PassiveAuth` (RFID passive authentication); `Doc.Recognition.RFID.ActiveAuth` (RFID active authentication); `Doc.Recognition.RFID.ChipAuth` (RFID chip authentication); `Doc.Recognition.NFC` (NFC); `Doc.Recognition.Other` (Other recognition) |
| Authenticity | `Doc.Authenticity.Verify` (Security features verify); `Doc.Authenticity.Liveness` (Document liveness); `Doc.Authenticity.UV` (UV); `Doc.Authenticity.IR` (IR); `Doc.Authenticity.Hologram` (Hologram); `Doc.Authenticity.PhotoSubstitution` (Photo substitution); `Doc.Authenticity.CrossCheck` (Text cross-check); `Doc.Authenticity.Other` (Other authenticity) |
| Quality | `Doc.Quality.Glare` (Glare); `Doc.Quality.Focus` (Focus); `Doc.Quality.Resolution` (Resolution); `Doc.Quality.Perspective` (Perspective); `Doc.Quality.Completeness` (Crop completeness); `Doc.Quality.Color` (Color) |
| Settings | `Doc.Settings.Thresholds` (Custom thresholds); `Doc.Settings.Templates` (Custom document templates); `Doc.Settings.FieldFilter` (Field filtering); `Doc.Settings.OutputImages` (Output images) |

A country bit limits which countries' documents are recognized. It does not enable OCR, MRZ, or barcode by itself. Country bits follow ISO 3166-1 alpha-2 in alphabetical order, without AQ, BV, HM, TF, and UM, which issue no identity documents:

```text
AD AE AF AG AI AL AM AO AR AS AT AU AW AX AZ BA BB BD BE BF BG BH BI BJ BL BM BN BO BQ BR BS BT BW BY BZ CA CC CD CF CG
CH CI CK CL CM CN CO CR CU CV CW CX CY CZ DE DJ DK DM DO DZ EC EE EG EH ER ES ET FI FJ FK FM FO FR GA GB GD GE GF GG GH
GI GL GM GN GP GQ GR GS GT GU GW GY HK HN HR HT HU ID IE IL IM IN IO IQ IR IS IT JE JM JO JP KE KG KH KI KM KN KP KR KW
KY KZ LA LB LC LI LK LR LS LT LU LV LY MA MC MD ME MF MG MH MK ML MM MN MO MP MQ MR MS MT MU MV MW MX MY MZ NA NC NE NF
NG NI NL NO NP NR NU NZ OM PA PE PF PG PH PK PL PM PN PR PS PT PW PY QA RE RO RS RU RW SA SB SC SD SE SG SH SI SJ SK SL
SM SN SO SR SS ST SV SX SY SZ TC TD TG TH TJ TK TL TM TN TO TR TT TV TW TZ UA UG US UY UZ VA VC VE VG VI VN VU WF WS YE
YT ZA ZM ZW
```

The Face SDK reports the Document SDK grant in `getLicenseStatus` and does not act on it.
