---
description: Show the current issue backlog grouped by status label. No arguments needed.
agent: build
subtask: true
---

Fetch and display the Git Tree Hut issue backlog from GitHub.

Run these commands and present a formatted summary:

```
gh issue list --label "backlog" --state open --json number,title,labels,assignees
gh issue list --label "spec-ready" --state open --json number,title,labels,assignees
gh issue list --label "arch-ready" --state open --json number,title,labels,assignees
gh issue list --label "impl-ready" --state open --json number,title,labels,assignees
gh issue list --label "tests-ready" --state open --json number,title,labels,assignees
gh issue list --label "changes-requested" --state open --json number,title,labels,assignees
gh issue list --label "review-approved" --state open --json number,title,labels,assignees
```

Display the results as a kanban-style table:

| Stage | # | Title |
|-------|---|-------|
| backlog | ... | ... |
| spec-ready | ... | ... |
| arch-ready | ... | ... |
| impl-ready | ... | ... |
| tests-ready | ... | ... |
| changes-requested | ... | ... |
| review-approved | ... | ... |

Then suggest the single highest-priority next action (e.g. "Issue #3 is arch-ready — run /implement 3 to start implementation").
