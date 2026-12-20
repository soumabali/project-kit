# Contributing

1. Fork the repository and create a branch from `main`.
2. Make your change. Keep stack rules in `project-layer/rules/stacks/` to 70 lines or fewer.
3. Run `bash tests/run.sh`. It must pass with zero warnings.
4. Add a line under `## [Unreleased]` in CHANGELOG.md.
5. Open a pull request that says what changed and why.

Never include secrets, client data, or real credentials in a commit, test fixture, or example.

## Developing the kit in depth
- `bash tests/run.sh` checks manifests, front matter, rule path matching, hooks (session context and the ask, auto,
  and off setup modes), the secret guard (credential formats, placeholders, every write path), the git guard, the
  command guard per autonomy, the quick check, the installer (detect, install, sync and rule migration, the task
  loop, rigor, autonomy, checks, starters, add-app, remove-app, adopt, uninstall, doctor), helper scripts, DESIGN.md
  lint, and `claude plugin validate --strict`. CI runs it on Linux and macOS, runs the Node suites (guards, quick check, `kit.mjs`) on Windows, and fails a
  release tag that still has an unfilled placeholder owner.
- The Maintenance workflow checks weekly that the versions the kit writes into projects are current
  (`node tests/check-pins.mjs`), and runs the skill trigger evals in `evals/` when started by hand.
- Bump `version` in `.claude-plugin/plugin.json`, add a CHANGELOG entry, then `claude plugin tag --push`.
- Stack rules live in `project-layer/rules/stacks/` with a `kit:` metadata line (display name, default commands, quick check)
  and `{{APP}}` path placeholders; keep each under 70 lines.
