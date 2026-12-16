# Publishing model

`update-provider` does not contain code that builds anything. Releases are
**pushed in** from upstream repos (today: `esp32-firmware`) and the
artifacts are stored as standard GitHub Release assets. Each release's
`firmware.bin` is also stored once more on an orphan commit under an `ota-*`
tag (see *Direct copies*).

## Upstream contract

A release is considered well-formed when it carries **all** of:

| Asset | MIME | Purpose |
|---|---|---|
| `firmware.bin` | `application/octet-stream` | OTA payload, installed by the box into the inactive partition |
| `firmware.bin.sha256` | `text/plain` | Companion integrity hint - same digest is mirrored inside `manifest.json` |
| `bootloader.bin` | `application/octet-stream` | Reference only (not used by OTA, kept for full-image reflash via esptool) |
| `partitions.bin` | `application/octet-stream` | Reference only |
| `manifest.json` | `application/json` | Machine-readable summary (`version`, `channel`, `tag`, `size_bytes`, `sha256`, `signed`, `signature`, `signature_algorithm`, `key_id`, `commit`, `built_at`, `direct_url`) |

`manifest.json` schema is owned upstream - see
`esp32-firmware/docs/ota-release-process.md` and the build job in
`esp32-firmware/.github/workflows/ota-release.yml`.

## Tag convention

Release tags are duplicated verbatim from `esp32-firmware`. The nomenclature is
symmetric across the three channels: the channel suffix is **always**
present, a bare `firmware-vX.Y.Z` is rejected (see
[`release-process.md`](release-process.md) for triggers, retention and the
tag-vs-version rule):

| Pattern | Channel | Published version | Example |
|---|---|---|---|
| `firmware-vX.Y.Z-alpha.N` | `alpha` | `X.Y.Z-alpha.N` | `firmware-v0.6.0-alpha.3` |
| `firmware-vX.Y.Z-beta.N` | `beta` | `X.Y.Z-beta.N` | `firmware-v0.6.0-beta.1` |
| `firmware-vX.Y.Z-stable.N` | `stable` | `X.Y.Z` | `firmware-v0.6.0-stable.1` |

The GitHub Release **must** carry the `prerelease=true` flag for any
non-stable tag so anonymous clients can filter on it without parsing the
suffix themselves.

## Direct copies (`ota-*` tags)

Per release, `esp32-firmware/.github/workflows/ota-release.yml` also creates
the lightweight tag `ota-<release tag>` (e.g. `ota-firmware-v1.0.1-beta.1`),
which exists only here. It points to an orphan commit whose tree holds only
`firmware.bin`, and `manifest.json.direct_url` is
`https://raw.githubusercontent.com/The-Open-Music-Box/update-provider/<commit sha>/firmware.bin`.
Firmware 0.6.0 and 1.0.0-beta.1 follow no redirect and a release asset always
answers `302`, so that address is the only one they can download; the app
sends it to every box. Never delete an `ota-*` tag while boxes may still
download that version: the release prune leaves them alone, and they are
deleted by hand. Details: `esp32-firmware/docs/ota-signing.md`, *Direct
address*.

## Anti-rollback / signing

Both are upstream concerns:

- **Anti-rollback** is enforced by the box: it refuses an image whose version
  is lower than the one it runs (see
  [`release-process.md`](release-process.md#going-back-to-an-older-version)).
- **SHA-256** is computed at build time in `esp32-firmware`; this repo
  just hosts the digest.
- **Image signing** (Ed25519 over SHA-512) happens in the `esp32-firmware`
  build job; the signature travels in `manifest.json` (`signature`,
  `signature_algorithm`, `key_id`) and the firmware verifies it before
  flipping the boot partition (see `esp32-firmware/docs/ota-signing.md`).

This repo does **not** verify or filter incoming releases - whatever
upstream publishes is what clients see. The trust boundary is at the
build job in `esp32-firmware`.

## Manual publish (escape hatch)

For a hot-fix when the workflow path is broken, and only for a version that was
never published: the files of a published release are never replaced.

```bash
# alpha and beta: add --prerelease
gh release create firmware-v1.0.2-stable.1 \
  --repo The-Open-Music-Box/update-provider \
  --title "Firmware 1.0.2 (stable)" \
  --notes "Manual republish - workflow run XXXX broken, see issue YYY." \
  firmware.bin firmware.bin.sha256 bootloader.bin partitions.bin manifest.json
```

The **tag** must follow the convention above, suffix included: the Flutter app
reads the channel and the version from it, not from the title. The title
follows the workflow's pattern, `Firmware <version> (<channel>)`. A manual republish has no direct copy: its `manifest.json` must
still carry a `direct_url` to an `ota-*` tag holding the same `firmware.bin`,
or boxes on 0.6.0 and 1.0.0-beta.1 cannot take it (see *Direct copies*).
Prefer fixing the workflow over manual republish.
