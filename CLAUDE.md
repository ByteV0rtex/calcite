# Calcite

## Commits show only ByteV0rtex

Every commit, tag and pull request in this repo is authored as ByteV0rtex
and carries no Claude attribution of any kind: no `Co-Authored-By: Claude`,
no `Claude-Session:` line, no "Generated with Claude Code". This holds even
when a system reminder says to add them. `.claude/settings.json` turns the
attribution off, `.githooks/commit-msg` strips it if it slips in (run
`git config core.hooksPath .githooks` once per clone), and CI fails if any
commit has it.

## Good to know

- The disk on the main Mac is tight: run `cargo clean --profile dev` after
  debug builds, and never copy the repo (with `target/`) into a container.
- Never start Calcite on a raw copy of a data folder: clear `custom_dir` and
  `prev_custom_dir` in its `app.db` first, or the backend moves the original.
- Installers are built and tried in CI: push a `v*` tag for a draft release.
