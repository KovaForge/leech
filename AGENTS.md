# KovaForge Leech

Leech is a native disk explorer in [Blood](https://github.com/ShareX/blood). It scans a drive, draws it as a treemap and moves what the user picks to the Trash. This is a public fork of [cyriltovena/leech](https://github.com/cyriltovena/leech). Linux comes first here. Keep macOS and Windows building.

## Code map

All `.blood` files share `namespace leech`.

- `main.blood`: start, window loop and the worker that runs slow system calls.
- `scan.blood`, `mounts.blood`, `disk.blood`: read the disk, decide which mounts belong to a scan, keep the totals.
- `drives.blood`, `desktop.blood`: physical drives, folder picker and Linux desktop tools.
- `bloat.blood`, `cargo_target.blood`: what counts as a cleanup candidate.
- `app.blood`, `bulk.blood`: state, messages, marks and the Trash rules. No I/O.
- `look.blood`, `map.blood`, `flow.blood`, `liquid.blood`: drawing.
- `worktrees.blood`: Git worktree checks, read only.
- `*_tests.blood`, `tools/linux-smoke.py`: tests.

## Start of a session

1. Use `grow-together`. Check the branch, then pull `origin/main` and `upstream/main` with fast-forward or a merge. Never rebase pushed commits.
2. Read [PATCHES.md](PATCHES.md) before you touch a dependency.
3. Read the `blood` skill before you write Blood.

## Blood pin

Take Blood libraries from `ShareX/blood`, branch `sharex`, at a full commit. Never use `anomalyco/blood` directly. When Blood or its UI library limits a feature, fix it in the fork and pin the new commit. Do not add a workaround or a patch file here.

## Safety rules

- Nothing is deleted. Leech only moves items to the Trash, after a review and a confirmation.
- A mark is a preview. `App.can_select_item` and `Disk.can_trash` decide what may move, and the worker checks the path again just before it does. A cache may have new content by then, but no mount or checkout. A personal folder may not have changed at all. A small gap before the Trash command remains.
- The home folder and standard folders such as Downloads never move as a whole, also when they look like a cache.
- An incomplete folder never moves. That includes a folder that contains a mount, a subvolume or an unreadable child.
- Count each file once. A new mount rule needs a test with bind mounts and snapshots in `desktop_tests.blood`.
- Test file operations on temporary folders only.

## Checks

Run all of these before you finish:

```sh
blood check
blood lint
blood test
blood build leech.main --release
python3 tools/linux-smoke.py ./leech
```

For scan changes, also run `./leech / --time` and compare it with `du -x` for each subvolume. For visual changes, look at the real window.

## Git and releases

- Use Conventional Commit titles, as in [CONTRIBUTING.md](CONTRIBUTING.md). Make one logical change per commit.
- Keep local paths, host names, tokens and private repository names out of commits, tests and screenshots.
- Never publish a release, push a tag or open an upstream issue or pull request without a request from the maintainer.

## Skills

| Skill | Where | Use |
|---|---|---|
| `grow-together` | global | Session start, upstream sync, fork patches |
| `blood` | global | Writing and debugging Blood |
| `conventional-commits` | global | Commit titles and version bumps |
| `desktop-ui-check` | global | Checking the real window |
| `changelog` | `.agents/skills/changelog/` | Release notes |
| `publish-release` | `.agents/skills/publish-release/` | A requested release |
