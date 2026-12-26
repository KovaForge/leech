---
name: publish-release
description: Publish a requested KovaForge Leech release. Covers the version, changelog, checks, packages, tag and verification. Use only when the maintainer asks for a release.
---

# Publish a release

Publish only when the maintainer asks for a release. A build, a passed check or a merged change is not a request.

## Before you start

1. Be on a clean `main`. Run `git fetch --tags origin` and `git pull --ff-only origin main`.
2. Fetch upstream without its tags: `git fetch --no-tags upstream`. Fork tags and upstream tags share the `vX.Y.Z` form.
3. Check that `vX.Y.Z` is free: `git tag -l vX.Y.Z` and `git ls-remote --tags origin vX.Y.Z` print nothing. Never reuse a tag.

## Version

The version is in one place: `VERSION` in `updates.blood`. `scripts/package-macos.sh` reads it from there. Raise `CFBundleVersion` in that script for each macOS release.

TODO: the update check in `updates.blood` and the Homebrew names still point to upstream. Decide on them before the first fork release, or a fork build offers upstream updates.

## Checks

Run the checks in `AGENTS.md`. Then, for each platform you ship:

- Linux: `nix build`, then `python3 tools/linux-smoke.py result/bin/leech`. Open the window once on a real desktop.
- macOS: `scripts/package-macos.sh`, then `tools/menu-smoke.sh`. Needs a Mac.
- Windows: a green run of `.github/workflows/windows.yml`.

Ship only what was built and opened. Name untested platforms in the notes.

## Packages

- macOS: `scripts/release-macos.sh` names its files `leech-<version>-macos-universal`.
- Windows: the artifact of `.github/workflows/windows.yml`.
- Linux: TODO, there is no package other than the Nix flake.
- TODO: no workflow publishes a release. Upload by hand.

Write SHA-256 checksums for every file to `SHA256SUMS`.

## Publish

1. Update `CHANGELOG.md` with the `changelog` skill.
2. Commit as `chore(release): X.Y.Z`, push, and wait for the workflows on that commit.
3. Tag that commit `vX.Y.Z` and push only that tag.
4. Create the GitHub release on `KovaForge/leech` with the changelog section as its text and attach the files.
5. Download each file again, compare its checksum and start it.
