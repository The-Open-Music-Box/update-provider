# update-provider

Public distribution endpoint for client-facing artifacts of TheOpenMusicBox
ecosystem. Today: ESP32 OTA firmware binaries published as GitHub Releases.

This repo is intentionally a thin artifact mirror. Source code lives in the
private `esp32-firmware` repo; the **compiled** firmware binaries land here
so the Flutter / iOS / Android clients can read
`https://api.github.com/repos/The-Open-Music-Box/update-provider/releases`
**anonymously** (no PAT, no auth-provider token - just an HTTPS GET).

> **Note.** The mobile clients above need no Worker. A single Cloudflare
> Worker (`workers/firmware-cors/`) does exist, but **only** to add CORS
> headers for the **browser** firmware flasher (web#193) - see
> "Active services". The artifacts themselves still live in GitHub Releases.

## What lives here

| Asset | Source | Trigger | Notes |
|---|---|---|---|
| `firmware.bin` | `esp32-firmware/.pio/build/production` | `firmware-vX.Y.Z-{alpha\|beta\|stable}.N` tag on `esp32-firmware` | OTA payload, written to the inactive partition |
| `bootloader.bin` | same | same | Reference only, not used by OTA |
| `partitions.bin` | same | same | Reference only |
| `manifest.json` | generated in workflow | same | `version`, `channel`, `tag`, `size_bytes`, `sha256`, `signed`, Ed25519 `signature` (`signature_algorithm`, `key_id`), `commit`, `built_at`, and `direct_url` (below) |
| `firmware.bin.sha256` | generated in workflow | same | Companion integrity hint |

Each release also gets a **direct copy** of its `firmware.bin` (esp32-firmware#1946):
the lightweight tag `ota-<release tag>` (e.g. `ota-firmware-v1.0.1-beta.1`)
points to an orphan commit whose tree holds only `firmware.bin`, and
`manifest.json.direct_url` is its address,
`https://raw.githubusercontent.com/The-Open-Music-Box/update-provider/<commit sha>/firmware.bin`.
Firmware 0.6.0 and 1.0.0-beta.1 follow no redirect, and a release asset
always answers `302`: that address is the only one they can download, so the
app sends it to every box. The release prune never deletes `ota-*` tags; they
are deleted by hand once nobody downloads that version any more. The
`.gitignore` rule on `*.bin` does not apply: the commit is made through the
Git Data API, never from a working tree.

The files of a published release are never replaced: a correction takes a new
version (since [esp32-firmware PR #2050](https://github.com/The-Open-Music-Box/esp32-firmware/pull/2050),
see [`docs/release-process.md`](docs/release-process.md#published-files-are-never-replaced)).

The release titles follow the `Firmware <version> (<channel>)` pattern produced
by `esp32-firmware/.github/workflows/ota-release.yml`, e.g.
`Firmware 1.0.2-beta.1 (beta)`, or `Firmware 1.0.2 (stable)` for the tag
`firmware-v1.0.2-stable.1`. Pre-releases
(`alpha` / `beta`) carry GitHub's "Pre-release" flag so anonymous clients
can filter on it.

## Who consumes this

- **Flutter app** (`flutter-app/lib/features/firmware_update/data/github_releases_client.dart`):
  reads the releases list, filters by channel parsed from the tag suffix,
  picks the newest, and hands the device the manifest's `direct_url`
  (`raw.githubusercontent.com`, served without redirect), or the release's
  `browser_download_url` when the manifest has none, via
  `POST /api/system/firmware/update`.
- **ESP32 firmware**: receives the URL and downloads it over HTTPS. The IDF
  CA bundle covers the cert chain - no per-host cert pinning needed.

End-to-end flow:

```
esp32-firmware tag push  ─►  ota-release.yml builds + signs
                                  │
                                  ▼
                          update-provider GitHub Release
                                  │   (this repo)
                                  ▼
                      Flutter app queries releases
                                  │
                                  ▼
                          User taps "Installer"
                                  │
                                  ▼
                       POST /api/system/firmware/update {url}
                                  │
                                  ▼
              download → verify signature → flash partition → reboot
```

## Why a separate repo?

- **Privacy boundary.** `esp32-firmware` stays private (source code) while
  the public-facing artifacts have their own surface - no risk of
  accidentally leaking source through repo visibility flips.
- **Anonymous reads.** GitHub Releases on a public repo are accessible
  without a PAT, so the mobile app doesn't need to ship a token or hit
  an auth provider just to check for an update.
- **Free CDN.** Asset downloads route through `objects.githubusercontent.com`
  which is a CDN - no bandwidth ops on our side.
- **Decoupling for the future.** Tomorrow we might host Telmi story
  bundles, RPi firmware images, or a static `index.json` here too. The
  repo name (`update-provider`, not `firmware-releases`) doesn't pin us
  to one product line.

## How releases get published

Triggered from `esp32-firmware` when a tag matching `firmware-v*` is
pushed. The workflow:

1. Refuses a tag that is already published, and a version that boxes
   running an already published release would refuse, verifies `APP_VERSION_CORE` in `include/version.h` matches
   the tag, and builds `firmware.bin` against the tagged commit with the
   tag's full version, which the box then reports (esp32-firmware#2025).
2. Computes SHA-256, packages with `bootloader.bin`, `partitions.bin`,
   and a generated `manifest.json`.
3. Publishes a GitHub Release **here** in `update-provider`, with the tag
   from `esp32-firmware` carried over verbatim (so the Flutter app can
   correlate a tag with a build hash).

See `esp32-firmware/docs/ota-release-process.md` for the human walkthrough
and `esp32-firmware/.github/workflows/ota-release.yml` for the source.

## Active services

- **`firmware-cors` Cloudflare Worker** (`workers/firmware-cors/`) - stateless
  CORS proxy on `https://fw.theopenmusicbox.com/{tag}/{asset}`. It exists
  solely so the **browser** firmware flasher (web#193, ESP Web Tools) can
  `fetch()` the release binaries: GitHub Release assets carry no CORS headers,
  which blocks cross-origin browser downloads. The Worker stores nothing
  durable (GitHub Releases stay the source of truth); it just adds CORS and an
  immutable edge cache. See `workers/firmware-cors/README.md`.

## What this repo does NOT do (yet)

- **No publish-side service.** No FastAPI, no scheduled job, no build step.
  Releases are still pushed in from `esp32-firmware`; this repo only stores
  artifacts and re-serves them (releases for clients, `firmware-cors` for the
  browser). Anti-rollback is enforced by the box itself, not here. If we later
  need release-history filtering or a custom channel index, the code can land
  in this same repo.
- **No image signing on the publish side.** The image is signed (Ed25519
  over SHA-512) at the `esp32-firmware/ota-release.yml` build stage, and
  the signature travels in `manifest.json`; see
  `esp32-firmware/docs/ota-signing.md`. Nothing is signed here.
- **No firmware code review or testing.** Validation happens in
  `esp32-firmware` (`pio run -e production` + HIL CI). This repo only
  stores what was already validated upstream.

## Repository conventions

- Default branch: `develop`. PRs branch off `develop` and merge back into
  it. Tag-based releases are cut from `develop`.
- Branch naming: `feat(scope):` / `fix(scope):` / `chore(scope):` /
  `docs(scope):` / `test(scope):` - same convention as the rest of the
  ecosystem.
- All PRs link an open issue. Tag releases follow SemVer; pre-releases
  use the `-alpha.N` / `-beta.N` suffix.

## Cross-repo references

- EPIC: [`esp32-firmware#744`](https://github.com/The-Open-Music-Box/esp32-firmware/issues/744)
- Browser flasher: [`web#193`](https://github.com/The-Open-Music-Box/web/issues/193) (consumes `fw.theopenmusicbox.com`)
- Tag convention: [`esp32-firmware/docs/ota-release-process.md`](https://github.com/The-Open-Music-Box/esp32-firmware/blob/develop/docs/ota-release-process.md)
- Signing posture: [`esp32-firmware/docs/ota-signing.md`](https://github.com/The-Open-Music-Box/esp32-firmware/blob/develop/docs/ota-signing.md)
- Client integration: [`flutter-app/lib/features/firmware_update/data/github_releases_client.dart`](https://github.com/The-Open-Music-Box/flutter-app/blob/develop/lib/features/firmware_update/data/github_releases_client.dart)
