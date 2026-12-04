# Changelog

All notable changes to `update-provider` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

`update-provider` itself has no shipping product. The version below tracks
the repo's own scaffolding / workflow contract, not the firmware tags it
mirrors - those are versioned independently in `esp32-firmware` and
attached to GitHub Releases verbatim.

## [Unreleased]

### Added
- Repo scaffolding: `README.md`, `LICENSE`, `.gitignore`, `docs/publishing.md`.
- Placeholder GitHub Actions workflow under `.github/workflows/` for the
  future mirror push pipeline.
- `workers/firmware-cors/`: stateless Cloudflare Worker adding CORS headers
  to release assets on `fw.theopenmusicbox.com` for the browser flasher
  (web#193), plus `.github/workflows/deploy-worker.yml` deploying it from
  `develop` on the self-hosted `node` runners ([#11](https://github.com/The-Open-Music-Box/update-provider/issues/11),
  [#16](https://github.com/The-Open-Music-Box/update-provider/issues/16)).
- `ota-*` tags: per firmware release, an orphan commit holding only
  `firmware.bin`, written by `esp32-firmware`'s `ota-release.yml` and served
  by raw.githubusercontent.com as `manifest.json.direct_url`
  ([esp32-firmware#1946](https://github.com/The-Open-Music-Box/esp32-firmware/issues/1946),
  [#22](https://github.com/The-Open-Music-Box/update-provider/issues/22)).

## [0.0.0] - Bootstrap

Empty initial state created on GitHub. See issue
[#1](https://github.com/The-Open-Music-Box/update-provider/issues/1).
