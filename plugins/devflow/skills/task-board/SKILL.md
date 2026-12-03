---
name: task-board
description: How devflow reads and updates tasks in the configured task manager (ClickUp, Jira, GitHub Issues or Azure Boards) - list by stage, create, move, comment, and link PRs. Load before any task-manager operation in a devflow repo.
---

# Task board adapter

Read `## Task manager` in `.devflow/config.md`. It gives the **Tool**, the
**Location**, and the **Status mapping** from devflow stages
(Backlog, Ready, In Progress, In Review, Done) to the tool's own status names.
Always use the mapped names, never the devflow names directly.

devflow needs these operations. Use whatever integration is connected for the
tool (an MCP server first, then its CLI). If none is available, tell the user
which connection is missing and stop. Never fall back to a different tool.

| Operation | Meaning |
|---|---|
| list(stage) | Tasks in a stage, highest priority first, ties oldest first |
| get(id) | Title, description, acceptance criteria, comments, tags |
| create(task, stage) | New task in the configured location at that stage |
| move(id, stage) | Change the task to the mapped status |
| comment(id, text) | Add a comment |
| tag(id, tag) | Add a tag/label such as `needs-design` |

## ClickUp
- Integration: ClickUp MCP server.
- Location: a list id. Stages are the list's statuses.
- PR link: put `CU-<task id>` in the branch name, PR title and commit footer;
  also comment the PR URL on the task.

## Jira
- Integration: Atlassian (Jira) MCP server.
- Location: a project key, e.g. `PAY`.
- list: JQL `project = <KEY> AND status = "<mapped>" ORDER BY priority DESC, created ASC`.
- move: Jira changes status through **transitions**; find the transition whose
  target is the mapped status. If none exists from the current status, comment
  and tell the user.
- Acceptance criteria may be in a custom field; check fields before the description.
- PR link: the issue key (`PAY-123`) in the branch name and PR title.

## GitHub Issues
- Integration: `gh` CLI (or a GitHub MCP server).
- Location: `owner/repo`, optionally `+ project <number>`.
- Without a project: stages are labels `status:backlog`, `status:ready`, etc.
  (or the mapped label names). move = remove the old status label, add the new.
  Priority = labels `priority:high|medium|low`.
- With a GitHub Project: stages are values of the project's `Status` field;
  use `gh project item-list` / `gh project item-edit`.
- PR link: `Closes #<n>` in the PR body (this also moves the issue to Done when
  the human merges).

## Azure Boards
- Integration: Azure DevOps MCP server if connected, otherwise the `az boards`
  CLI (`az extension add --name azure-devops`, then `az devops login`).
- Location: `org/project`, plus an area path if configured.
- Work item states differ by process (Agile: New/Active/Resolved/Closed;
  Scrum: New/Approved/Committed/Done; Basic: To Do/Doing/Done), which is why the
  status mapping matters. A Board column can also be mapped if the team uses
  custom columns.
- list: WIQL `SELECT [System.Id] FROM WorkItems WHERE [System.TeamProject] = '<project>' AND [System.State] = '<mapped>' ORDER BY [Microsoft.VSTS.Common.Priority], [System.CreatedDate]`.
- Acceptance criteria: the `Microsoft.VSTS.Common.AcceptanceCriteria` field when present.
- PR link: `AB#<id>` in the PR title or body (needs the Azure Boards app on the
  GitHub repo).
