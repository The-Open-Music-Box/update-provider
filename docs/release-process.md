# Release process

Authoritative reference for cutting an ESP32 firmware release in the
TheOpenMusicBox ecosystem. The actual build pipeline lives in
[`esp32-firmware/.github/workflows/ota-release.yml`](https://github.com/The-Open-Music-Box/esp32-firmware/blob/develop/.github/workflows/ota-release.yml);
this document describes the **policy** (who cuts what, in which
channel, with what retention) and the **operator quickstart**.

> Only the project owner (Jonathan Piette) cuts stable releases. Every
> channel, alpha included, is cut by a manual dispatch: nothing is published
> when a pull request is merged.

## TL;DR

| I want to… | What happens |
|---|---|
| **Try develop right now** | Run the **Auto tag** workflow on `esp32-firmware` - ref = `develop`, channel = `alpha`. Once published, pick the "alpha" channel in the Flutter app → "Vérifier les mises à jour" → install the newest tag. Refused once a beta or the stable of the same `X.Y.Z` is out (see *Publication guard*). |
| **Have testers preview a feature** | Run the **Auto tag** workflow on `esp32-firmware` - ref = the alpha you are blessing, channel = `beta`. It cuts the tag, the release workflow publishes it. |
| **Ship to production boxes** | Same workflow, channel = `stable`, ref = the beta you are blessing. |
| **Go back to an older version** | Not possible over the air: the box refuses a lower version. Publish the old code under a new, higher version, or flash the box over USB (see *Going back to an older version*). |
| **Fix a published release** | Publish a new version. The files of a published release are never replaced (see *Published files are never replaced*). |

## Channels

There are three channels, and **the tag nomenclature is symmetric
across all three** - the channel suffix is always present:

| Channel | Trigger | Tag pattern | Published version | Retention | Who consumes it |
|---|---|---|---|---|---|
| **alpha** | **Auto tag** workflow, dispatched on `develop` (or any ref) | `firmware-vX.Y.Z-alpha.N` | `X.Y.Z-alpha.N` | Last **5** releases | Internal dogfooding |
| **beta** | **Auto tag** workflow, dispatched on the ref being blessed | `firmware-vX.Y.Z-beta.N` | `X.Y.Z-beta.N` | Last **10** releases | External testers, pre-release validation |
| **stable** | **Auto tag** workflow, dispatched on the ref being blessed | `firmware-vX.Y.Z-stable.N` | `X.Y.Z` | **All** releases (never deleted) | Production boxes |

Nobody hand-crafts a tag: the `Auto tag` workflow computes it from `APP_VERSION_CORE`
(the bare `X.Y.Z` in `include/version.h`) plus the next free iteration for that channel, so the mandatory suffix cannot be
fat-fingered. What a human decides is *which commit* gets promoted, and *to which
channel* - that is the dispatch. Alpha used to be cut on every merge to
`develop`; it has been a dispatch like the two others since
[esp32-firmware#1376](https://github.com/The-Open-Music-Box/esp32-firmware/issues/1376).

### Retention - why old alphas disappear

Each release carries a `firmware.bin` of a few MB plus a bootloader, a
partition table and a manifest. Left alone they would pile up until storage
becomes the blocker. So every successful cut
prunes its own channel, on **both** repos (archival + public mirror), deleting the
assets *and* the git tag:

- **alpha** - the 5 most recent are kept
- **beta** - the 10 most recent are kept
- **stable** - never pruned; a shipped build stays forever

The prune trims *to quota* rather than dropping a single release, so a backlog is
caught up on the next cut instead of accumulating.

A **bare `firmware-vX.Y.Z` tag is rejected**, and so is any other suffix.
The three channels never diverge in shape.

### Tag vs published version

The *tag* is symmetric; the *version* stays clean SemVer:

- **stable drops its suffix** - `firmware-v0.5.3-stable.1` publishes
  version `0.5.3`. That matters: in SemVer, `0.5.3-stable.1` sorts *below*
  `0.5.3`. Dropping the suffix keeps "is this release newer than what
  I am running?" correct.
- **alpha and beta keep theirs** - they are genuine SemVer pre-releases, and
  `0.6.0-beta.2` correctly sorts below `0.6.0`.

The `-stable.N` counter is therefore `1` in practice: since esp32-firmware#2025
the publication guard below refuses a `stable.2` next to a published `stable.1`
(same version). Any correction after a stable needs an `APP_VERSION_CORE` bump -
two different binaries must never ship under the same version.

### What the box reports

From firmware 1.0.2 (esp32-firmware#2025), the image reports the **published
version** itself: the release workflow builds it with the tag's version, so a
box on `firmware-v1.0.2-beta.2` reports `1.0.2-beta.2`, and one on
`firmware-v1.0.2-stable.1` reports `1.0.2`. A box compares the version
stamped in a downloaded image with its own and refuses a lower one.

Releases up to 1.0.1 embedded the bare `X.Y.Z`: a box on
`firmware-v1.0.1-beta.1` reports `1.0.1`, which SemVer ranks above any
`1.0.1-*` pre-release.

### Publication guard

The `Auto tag` workflow (before pushing the tag) and the release workflow
(before building, so a tag pushed by hand is covered too) refuse a version
that is not strictly above what a box running **any** release published here
reports, all channels together. Such a release would reach no box running a
higher version: each would answer 409. So a pre-release of `1.0.1` or lower
is refused; once `X.Y.Z-beta.1` is out no alpha of `X.Y.Z` can be cut; once
`X.Y.Z-stable.1` is out nothing more of `X.Y.Z` can (bump `APP_VERSION_CORE`
first); and once `1.1.0-alpha.1` is out, a `1.0.3` hotfix is refused too.
A ref older than esp32-firmware#2025 carries the old workflows, without the
guard: never promote one.

### Published files are never replaced

Since [esp32-firmware PR #2050](https://github.com/The-Open-Music-Box/esp32-firmware/pull/2050),
the release workflow refuses a tag that is already published, before it builds
anything. The `firmware-cors` Worker tells Cloudflare and browsers to keep each
file for one year (`immutable`): replacing one could hand the web flasher an
old file, or a mix of two builds. So:

- **A correction takes a new version**: the next `-beta.N`, or a bumped
  `APP_VERSION_CORE` once the stable is out.
- **Never delete a release to publish its version again**: the Worker may still
  serve the deleted files.
- **A run that stopped halfway** (archive published, `update-provider` not) is
  finished with **"Re-run failed jobs"**, which publishes the same files. Do not
  use "Re-run all jobs": it is refused before any build, because the archive
  already holds that tag, and the run can no longer be finished. GitHub offers
  re-runs for 30 days; past that, or after "Re-run all jobs", release a new
  version.
- **A run uses the workflow of its own commit.** Re-running a release made
  before that PR, or dispatching the release workflow on such a tag, still
  overwrites its files: never do it.

The case table is in `esp32-firmware/docs/ota-signing.md`, *Published files are
never replaced*.

### Going back to an older version

The box refuses to go back. Since 0.6.0 it compares the version stamped in the
signed image with the one it runs, and refuses a lower one
(`version_downgrade`). When the request itself declares a lower version, it
answers `409` at once. The app only offers a version higher than the installed
one.

To withdraw a bad release from the field, publish the previous code under a new
version, higher than the bad one. A single box can be flashed over USB, where
this check does not apply: it runs in the firmware during an over-the-air
update. There is no hardware anti-rollback (eFuse) yet, see
[esp32-firmware#887](https://github.com/The-Open-Music-Box/esp32-firmware/issues/887).

### Alpha - a build of `develop`

The maintainer dispatches the **Auto tag** workflow with **ref** = `develop` and
**channel** = `alpha`. It publishes nothing by itself: it pushes
`firmware-v{APP_VERSION_CORE}-alpha.{N}`, N being the next free iteration, and
that tag starts the release workflow.

If the latest alpha was `firmware-v1.1.0-alpha.7` and `APP_VERSION_CORE` in
`version.h` is still `1.1.0`, the next dispatch produces
`firmware-v1.1.0-alpha.8`. If a maintainer bumps `APP_VERSION_CORE` to
`1.2.0`, the next alpha is `firmware-v1.2.0-alpha.1` - the counter
resets per base version. A commit that already carries an alpha tag is not cut
twice.

Retention is enforced after each publish: the workflow lists alpha
releases newest-first and deletes everything past index 5, including
the associated assets and tag. Devices that already downloaded an
expired alpha keep running it (no remote pull); they simply won't see
it in the "Vérifier les mises à jour" list anymore.

### Beta - a blessed alpha

Beta releases gate features for external testers. They require a deliberate
decision: which alpha proved good enough? The maintainer dispatches the **Auto
tag** workflow on `esp32-firmware` with:

- **ref** = the alpha tag being blessed (e.g. `firmware-v0.6.0-alpha.7`)
- **channel** = `beta`

The workflow reads `APP_VERSION_CORE` at that ref, cuts `firmware-v0.6.0-beta.N` (N =
next free beta iteration for that version), and pushes it. The tag push triggers
the release workflow, which builds, signs and publishes. Retention: the last 10
betas.

### Stable - a blessed beta

Stable releases ship to production boxes. Same workflow, **channel** = `stable`,
**ref** = the build being shipped (typically the beta that passed validation).
The tag is `firmware-v0.6.0-stable.N`; the *published version* is `0.6.0` (see
"Tag vs published version" above). Stable is never pruned.

> `release` is **not** the promotion mechanism. It is an orphan
> deployment-journal branch - no source, written only by CI, one squashed commit
> per deployment (see the org branch-governance convention). Do not merge into
> it by hand.

Pre-condition, both channels: `APP_VERSION_CORE` must already be the version you
mean to ship. The release workflow verifies the tag's triplet against
`include/version.h` and refuses a mismatch - bump `APP_VERSION_CORE` on `develop`
first if needed.

## Where the artifacts live

Each release publishes the same five assets to both repos, the
`esp32-firmware` archive first:

| Asset | Purpose |
|---|---|
| `firmware.bin` | OTA payload, installed by the box into the inactive partition |
| `firmware.bin.sha256` | Companion integrity hint |
| `bootloader.bin` | Reference (full-image reflash via esptool) |
| `partitions.bin` | Reference |
| `manifest.json` | Machine-readable summary (`version`, `channel`, `tag`, `size_bytes`, `sha256`, `signed`, `signature`, `signature_algorithm`, `key_id`, `commit`, `built_at`, `direct_url`) |

Before either release is published, the workflow also writes the **direct
copy** into `update-provider` (esp32-firmware#1946): the tag `ota-<release tag>`
on an orphan commit that holds only `firmware.bin`. It downloads
`https://raw.githubusercontent.com/The-Open-Music-Box/update-provider/<commit sha>/firmware.bin`
without following redirects, checks it answers `200` with the manifest's
sha256, and records it as `manifest.json.direct_url`; if it cannot, nothing is
published. Boxes on 0.6.0 and 1.0.0-beta.1 follow no redirect and can only
download that address. A re-run keeps the tag when it already holds the same
bytes; it moves it only when no release of that tag is published yet. The retention prune never deletes `ota-*` tags: they
are deleted by hand once nobody downloads that version any more.

**`update-provider` (public)** is the consumer-facing mirror. The
Flutter app and any other client read from
`https://api.github.com/repos/The-Open-Music-Box/update-provider/releases`
anonymously.

**`esp32-firmware` (private)** keeps the archival copy. Maintainers
have access for historical reference, debug, or worst-case manual
flash.

A delete on `esp32-firmware` does **not** propagate here. The retention prune
of the release workflow trims each repository on its own. To delete a release by
hand, do it on both, this one first since it is the one users see:

```bash
gh release delete <tag> --repo The-Open-Music-Box/update-provider --cleanup-tag
gh release delete <tag> --repo The-Open-Music-Box/esp32-firmware --cleanup-tag
```

Two copies outlive it: the `ota-*` direct copy stays reachable at its raw
address until its tag is deleted by hand, and the `firmware-cors` Worker may
serve the files it has cached for up to one year. No client lists the version
any more.

## Operator quickstart

For the maintainer cutting a release.

### Alpha

```bash
gh workflow run "Auto tag (alpha / beta / stable)" \
    --repo The-Open-Music-Box/esp32-firmware \
    --ref develop \
    -f channel=alpha
```

### Beta

```bash
# 1. Decide which alpha you are blessing:
gh release list --repo The-Open-Music-Box/update-provider --limit 10

# 2. Cut the beta from that exact alpha tag:
gh workflow run "Auto tag (alpha / beta / stable)" \
    --repo The-Open-Music-Box/esp32-firmware \
    --ref firmware-v0.6.0-alpha.7 \
    -f channel=beta
```

The workflow cuts `firmware-v0.6.0-beta.N`; the release workflow builds, signs
and publishes it. A few minutes later it lands on `update-provider` and beta
testers see it on their next check.

### Stable

```bash
# APP_VERSION_CORE must already be the version you are shipping. If not, bump it
# on develop FIRST, then cut and validate its alpha and beta before the stable:
#   sed -i '' 's/APP_VERSION_CORE "0.5.0"/APP_VERSION_CORE "0.5.1"/' include/version.h

# Cut the stable from the build you validated (typically the beta):
gh workflow run "Auto tag (alpha / beta / stable)" \
    --repo The-Open-Music-Box/esp32-firmware \
    --ref firmware-v0.5.1-beta.2 \
    -f channel=stable
```

The workflow cuts `firmware-v0.5.1-stable.1` from that ref, and the release is
published as version `0.5.1`. No hand-written tag: the shape is machine-made,
only the choice of build is yours.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Workflow rejects the tag as non-conforming | Bare stable (`firmware-v0.5.1`), missing `.N`, or an unknown suffix (`-rc.1`, `-issue.42`) | Use the symmetric form `firmware-vX.Y.Z-{alpha\|beta\|stable}.N`. The three channels are the only ones that exist |
| Workflow rejects the tag prefix | Wrong prefix | Use `firmware-v…`, the `v…` namespace is reserved for the legacy contracts release flow |
| "APP_VERSION_CORE ... does not match tag" build error | `version.h` not bumped to match the tag X.Y.Z | Bump `version.h`, recommit, retag |
| "boxes on firmware-v... report ..., above ...: they would refuse it." or "boxes on firmware-v... already report ...: ... would not be newer for them." | The version is not strictly above a release already published (publication guard) | Bump `APP_VERSION_CORE` above every published version, then cut again |
| Release archived to esp32-firmware but not on update-provider | The step "Publish to update-provider" failed after the archival one | Read the log of that step, then use "Re-run failed jobs" on that run, never "Re-run all jobs": the archived release is left as is and the missing one is created with the same files |
| "... is already published on ... The files of a published release are never replaced." | The tag is already released, or was published halfway | Follow the message: a new version for a correction, "Re-run failed jobs" for a run that stopped halfway (see *Published files are never replaced*) |
| The publish job stops at a "Generate ... token" step or at "Verify mirror credential reaches update-provider", nothing is published | The tmb-release-bot GitHub App is not installed on `esp32-firmware` or on `update-provider` (with `contents: write`), or its secrets `TMB_RELEASE_BOT_APP_ID` / `TMB_RELEASE_BOT_PRIVATE_KEY` are missing or invalid | Fix the App installation or the secrets, then re-run the failed job. The token itself is minted on each run: nothing to rotate |
| Flutter app shows "Erreur inattendue" on check | update-provider unreachable or returns 404 | Verify the asset bundle was published; confirm anonymous `curl https://api.github.com/repos/.../update-provider/releases` returns ≥1 result for the channel |
| The box refuses an update with `409` "Declared firmware version is older than the running firmware", or with the error `version_downgrade` | Anti-rollback: the image is older than what the box runs | Publish a higher version, or flash the box over USB (see *Going back to an older version*) |

## Cross-repo references

- Workflow: [`esp32-firmware/.github/workflows/ota-release.yml`](https://github.com/The-Open-Music-Box/esp32-firmware/blob/develop/.github/workflows/ota-release.yml)
- Signing roadmap (Phase 2): [`esp32-firmware/docs/ota-signing.md`](https://github.com/The-Open-Music-Box/esp32-firmware/blob/develop/docs/ota-signing.md)
- Security hardening backlog: [esp32-firmware#887](https://github.com/The-Open-Music-Box/esp32-firmware/issues/887)
- Client integration: [`flutter-app/lib/features/firmware_update/data/github_releases_client.dart`](https://github.com/The-Open-Music-Box/flutter-app/blob/develop/lib/features/firmware_update/data/github_releases_client.dart)
- EPIC: [esp32-firmware#744](https://github.com/The-Open-Music-Box/esp32-firmware/issues/744)
