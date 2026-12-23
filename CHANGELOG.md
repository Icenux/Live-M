# Changelog

All notable changes to Live-M are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/). Release tags are `X.Y.Z` (no `v`).

## [Unreleased]

## [2.1.1] - 2026-12-23

### Added

- `CHANGELOG.md` and `SECURITY.md`.
- Ruff lint configuration in `pyproject.toml` and a `.pre-commit-config.yaml` (YAML/TOML checks, private keys,
  gitleaks, ruff).
- `uv.lock` with the tested dependency versions; Dependabot keeps it current.

### Changed

- Dependabot runs on Mondays at 06:00 Europe/Prague.
- The repository history uses the GitHub noreply address of the author; the tags `v2.0`, `2.0.0` and `2.1.0` point
  to the rewritten commits with the same content.
- The Arch Linux install test in the release workflow uses an image pinned to a digest.

## [2.1.0] - 2026-11-25

### Added

- Optional top-processes panel (top 5 by CPU and by RAM), toggled with `p` or `--procs`. It is sampled only while
  shown, every 3 s, and is hidden (and not sampled) in a terminal that is too small.
- Unit tests of the process sampler and CI on every supported Python version.

### Changed

- The minimum Python version is 3.10.
- The footer reads the version from `livem.__version__`.
- nfpm 2.49.0; GitHub Actions are pinned to commit SHAs and updated by Dependabot.

### Fixed

- Quitting no longer clears the terminal history (the `reset` call was removed).
- The Wi-Fi interface is detected by the kernel (`/sys/class/net/<iface>/wireless` or `phy80211`) instead of by its
  name; with several interfaces the one that is up wins. The name-based fallback (`wl*`, `ww*`) remains.

## [2.0.0] - 2026-11-07

### Added

- Arch Linux package (`.pkg.tar.zst`) next to the `.deb`.
- The `.deb` sets up the shared Icenux APT repository, so later versions arrive with `apt upgrade`.

### Changed

- The repository holds the source code (a Python package with `pyproject.toml`) instead of a prebuilt `.deb`.
- Repository links point to the Icenux organization.

## [2.0] - 2026-06-18

First tagged version (tag `v2.0`), published as a prebuilt `.deb`.

[Unreleased]: https://github.com/Icenux/Live-M/compare/2.1.1...HEAD
[2.1.1]: https://github.com/Icenux/Live-M/compare/2.1.0...2.1.1
[2.1.0]: https://github.com/Icenux/Live-M/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/Icenux/Live-M/compare/v2.0...2.0.0
[2.0]: https://github.com/Icenux/Live-M/releases/tag/v2.0
