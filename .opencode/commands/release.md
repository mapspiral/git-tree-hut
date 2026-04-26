---
description: Cut a release. Bumps version, updates changelog, tags, pushes, monitors CI. Usage: /release <version> (e.g. /release 0.2.0)
agent: release-engineer
subtask: true
---

Cut release v$ARGUMENTS for Git Tree Hut.

Steps:
1. Confirm all issues tagged for this release have `review-approved` label.
2. Confirm `main` branch CI is green: `gh run list --branch main --limit 5`.
3. Compare proposed version `$ARGUMENTS` against latest tag to confirm it's a valid semver bump: `git tag --sort=-v:refname | head -5`.
4. Update version to `$ARGUMENTS` in:
   - `src-tauri/Cargo.toml` (`version = "$ARGUMENTS"`)
   - `src-tauri/tauri.conf.json` (`"version": "$ARGUMENTS"`)
   - `package.json` (`"version": "$ARGUMENTS"`)
5. Update `CHANGELOG.md` — add a new section at the top for v$ARGUMENTS using `git log` since last tag.
6. Commit all version file changes: `git commit -am "chore: release v$ARGUMENTS"`
7. Tag the commit: `git tag v$ARGUMENTS`
8. Push: `git push && git push origin v$ARGUMENTS`
9. Monitor the release workflow: `gh run watch`
10. Report the GitHub Release URL once complete.

Abort and report clearly if:
- Any targeted issues lack `review-approved`
- `main` CI is not green
- The version string is not a valid semver bump
