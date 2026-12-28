# GitHub Actions and Hatchet

Hatchet runs RBXport PR validation and releases.

## Apple Silicon builds in the einaralex repository

`apple-silicon-download.yml` builds an unsigned arm64 DMG on GitHub's hosted
`macos-26-intel` runner for pull requests to `main`. After a push or merge to
`main`, it publishes the verified DMG as the latest GitHub Release. The direct
download URL is
`https://github.com/einaralex/rbxporteng/releases/latest/download/rbxport-apple-silicon.dmg`.

Upstream's Hatchet validation and release workflows use infrastructure that is
not available in this repository. The local Apple Silicon workflow handles the
fork's builds and releases.

## Upstream workflows

- `validate-pr` receives signed PR events from GitHub and reports
  `Hatchet / Validate` on the exact commit.
- `rbxport-release` is the manual release workflow. See
  [Releases](../../docs/development/releases.md).
- `rbxport-release-nightly` is planned for the nightly channel; see
  [Channels](../../docs/development/releases.md#channels).


- `rbxport-nix-update` refreshes the flake lock and source-build
  hashes at 06:00 UTC on the first day of each month. It smoke-tests the pinned
  package before pushing any changes to `dev`. The release workflow separately
  smoke-tests the new AppImage and updates the published pin.

- `scripts/publish-apt-repo.sh` is the release flow's final task that publishes
  the signed APT repository; see [Releases](../../docs/development/releases.md#apt-repository).

The remaining GitHub Actions workflows handle issue labels and event-driven
support sync.
