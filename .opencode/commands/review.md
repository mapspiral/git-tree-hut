---
description: Review code for a tests-ready issue. Usage: /review <issue-number>
agent: reviewer
subtask: true
---

Run the full code review workflow for GitHub issue #$ARGUMENTS.

Steps:
1. Verify the issue has the `tests-ready` label using `gh issue view $ARGUMENTS`.
2. Read the spec at `docs/specs/$ARGUMENTS-*.md` for acceptance criteria.
3. Run `git diff main...HEAD` (or the feature branch diff) to see all changes.
4. Work through every item on the review checklist in your instructions.
5. Produce a structured review report in the format specified in your instructions.
6. If APPROVE: add `review-approved` label and post the report as a GitHub comment.
7. If REQUEST CHANGES: add `changes-requested` label and post the report as a GitHub comment listing all BLOCKERs clearly.

When done, output the full review report showing:
- APPROVE or REQUEST CHANGES decision
- All findings with severity, location, and suggested fix
