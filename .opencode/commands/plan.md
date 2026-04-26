---
description: Plan a GitHub issue — decompose it into a full spec ready for implementation. Usage: /plan <issue-number>
agent: planner
subtask: true
---

Run the full planning workflow for GitHub issue #$ARGUMENTS.

Steps:
1. Fetch the issue with `gh issue view $ARGUMENTS` to read its full body and existing labels.
2. Check `docs/specs/` to see if a spec already exists for this issue.
3. Write or update the spec at `docs/specs/$ARGUMENTS-<slug>.md` using the spec template in your instructions.
4. Add the `spec-ready` label to the issue.
5. Post a GitHub comment on the issue with the path to the spec file and a summary of acceptance criteria.

When done, report:
- Path to the spec file created/updated
- Count of acceptance criteria
- Any open questions that need human input before architecture can begin
