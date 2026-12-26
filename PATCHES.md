# Patches in this fork

Upstream: [cyriltovena/leech](https://github.com/cyriltovena/leech), branch `main` (MIT).
Base: `83f89499af33a671d0af0fe3e1744570959763e8` (0.1.10).
List our commits: `git log --no-merges upstream/main..main`.

Pull upstream before work. Keep one commit per change, so each can be dropped when upstream ships it or offered back. Changes 2 to 4 came in together and share one commit.

## Changes to Leech

| # | Where | What | Upstream |
|---|---|---|---|
| 1 | `package.blood`, `package.lock`, `package.nix`, `flake.nix` | The Blood libraries come from `ShareX/blood`. The Linux material patch in `tools/` is gone, because the fork has it. | Fork only |
| 2 | `mounts.blood`, `scan.blood`, `disk.blood` | A scan of `/` includes subvolumes such as `/home` once and stays off snapshots and other drives. | Not offered yet |
| 3 | `drives.blood`, `desktop.blood`, `app.blood`, `look.blood` | Physical drive switcher with number keys, and the live free space meter. | Not offered yet |
| 4 | `bulk.blood`, `app.blood`, `look.blood`, `main.blood` | Mark any folder or file on Linux. Move eligible personal items to the Trash. | Not offered yet |
| 5 | `cli.blood`, `cli_tests.blood`, `bloat.blood`, `disk.blood`, `main.blood` | Headless CLI agent access (`list`, `clean`, `--json`, filters, `--help`, `--version`, exit codes) reusing the window's Trash rules and last-second re-checks. | Not offered yet |

## Blood pin

`toml`, `ui` and `ui.tokens` in `package.blood` come from [ShareX/blood](https://github.com/ShareX/blood), branch `sharex`, at `228ccba7631112894bd6202a72a3a4be3473856c`. Never point them at `anomalyco/blood`.

Fix a limit of Blood or `pkg/ui` there, not here:

1. Make one commit with a test on `sharex`, and add a row to its `PATCHES.md`.
2. Pin the new full commit in every ShareX dependency in `package.blood`.
3. Run `blood pkg lock` and `blood pkg fetch`, then update the hash of the dependency fetch in `package.nix`.
4. Run the full checks in [AGENTS.md](AGENTS.md).

Leech needs patch 36 of that fork, which draws WGSL materials on Linux. It is based on [cyriltovena/leech#22](https://github.com/cyriltovena/leech/pull/22) by Aravinth-Earth (MIT).

Two parts still come from the original project:

- `transfusion` names `semver` from `anomalyco/blood` in its own manifest.
- `package.nix` and `.github/workflows/windows.yml` download the unmodified Blood 0.0.23 compiler. The fork publishes no compiler builds.

`tools/blood-ui-windows-materials.patch` still applies to the Windows build. Check it after each new pin.
