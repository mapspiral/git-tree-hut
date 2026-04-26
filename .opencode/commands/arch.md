---
description: Design the architecture for a spec-ready issue. Usage: /arch <issue-number>
agent: architect
subtask: true
---

Run the full architecture workflow for GitHub issue #$ARGUMENTS.

Steps:
1. Verify the issue has the `spec-ready` label using `gh issue view $ARGUMENTS`.
2. Read the spec at `docs/specs/$ARGUMENTS-*.md`.
3. Produce an ADR at `docs/adr/$ARGUMENTS-<slug>.md` following the ADR template in your instructions.
4. Scaffold empty files: Rust command stubs in `src-tauri/src/`, TypeScript type files and IPC wrappers in `src/lib/`, and empty React component skeletons in `src/components/`.
5. Add the `arch-ready` label to the issue.
6. Post a GitHub comment summarizing the architecture decisions and listing all scaffolded files.

When done, report:
- ADR file path
- All scaffolded files created
- Any decisions that need human review before implementation
