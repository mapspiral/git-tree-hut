---
description: Write and run tests for an impl-ready issue. Usage: /test <issue-number>
agent: tester
subtask: true
---

Run the full testing workflow for GitHub issue #$ARGUMENTS.

Steps:
1. Verify the issue has the `impl-ready` label using `gh issue view $ARGUMENTS`.
2. Read the spec at `docs/specs/$ARGUMENTS-*.md` to get all acceptance criteria.
3. Write Rust unit tests (inline `#[cfg(test)]`) for every backend function touched.
4. Write TypeScript / Vitest tests for every component and IPC wrapper touched.
5. Run `cargo test` in `src-tauri/` — all tests must pass.
6. Run `pnpm vitest run` — all tests must pass.
7. Run `cargo clippy -- -D warnings` — zero warnings.
8. Run `pnpm tsc --noEmit` — zero errors.
9. Update the Test Plan section of the spec with the actual tests written.
10. Add the `tests-ready` label to the issue.
11. Post a GitHub comment with a summary: number of tests written, all checks green.

When done, report:
- Test files created or modified
- Test counts (Rust / TS separately)
- Results of all check commands
