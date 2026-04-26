---
description: Implement a feature for an arch-ready issue. Usage: /implement <issue-number>
agent: implementer
subtask: true
---

Run the full implementation workflow for GitHub issue #$ARGUMENTS.

Steps:
1. Verify the issue has the `arch-ready` label using `gh issue view $ARGUMENTS`.
2. Read the spec at `docs/specs/$ARGUMENTS-*.md` and ADR at `docs/adr/$ARGUMENTS-*.md`.
3. Implement every acceptance criterion in the spec, one at a time.
4. After each logical chunk of work, run `cargo check` (in `src-tauri/`) or `pnpm tsc --noEmit` to confirm no compile errors.
5. Check off each acceptance criterion in the spec file as you complete it.
6. Run `cargo fmt` and `pnpm prettier --write src/` before finishing.
7. Add the `impl-ready` label to the issue.
8. Post a GitHub comment listing what was implemented and any open questions noted.

When done, report:
- Files modified or created
- Acceptance criteria completed (list them)
- Any items flagged in Open Questions
