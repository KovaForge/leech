---
name: changelog
description: Write or update CHANGELOG.md for KovaForge Leech from the git history and the code. Use before a release or when asked for release notes.
---

# Changelog

`CHANGELOG.md` in the repository root covers this fork. Create it with the first fork release. Upstream keeps its notes on its own release pages; do not copy them.

## Format

```markdown
# Changelog

## [X.Y.Z](https://github.com/KovaForge/leech/releases/tag/vX.Y.Z) - YYYY-MM-DD

One or two sentences on what changed for the user.

### Added
### Changed
### Fixed
### Known limits
```

Newest version first. Leave out empty headings. Keep unreleased work under `## Unreleased`.

## Steps

1. Find the range: `git describe --tags --abbrev=0`, then `git log <tag>..HEAD --no-merges --oneline`. Without a fork tag, start at the base commit in `PATCHES.md`.
2. Keep changes from upstream in one line that names the upstream version.
3. Write for people who use Leech. Say what they can do now, not which function changed. No commit hashes.
4. Check each claim in the code or the running app. Name the platform when a change is not on all three.
5. Under **Known limits**, list the platforms that nobody tested and anything a user could trip over.
