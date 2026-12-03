---
name: workflow-rules
description: The devflow rules - board stages, task format, branch/commit/PR naming, quality gates and agent roles. Load before planning tasks, picking up a task, or opening a PR in a repo that uses devflow.
---

# devflow rules

Tasks drive all work. Never write code that has no task.

Project settings live in `.devflow/config.md`. If it is missing, tell the user to
run `/devflow:start` (template to fill in) or `/devflow:setup` (guided interview)
and stop. If a required field still has a `<...>` placeholder, name the fields
and tell the user to fill them or run `/devflow:check`, and stop. Task-manager operations follow the
devflow:task-board skill.

## Board stages

| Stage | Who moves a task INTO it | Meaning |
|---|---|---|
| Backlog | `/devflow:plan` | Written, not approved yet |
| Ready | **human only** | Approved to build. The only stage Claude picks work from |
| In Progress | `/devflow:next-task` | Branch exists, work started |
| In Review | `/devflow:next-task`, after qa-reviewer approves | PR open, tests green, review passed |
| Done | **human only** | PR merged |

- Claude never moves a task into **Ready** or **Done**.
- Pick the highest-priority task in Ready; ties go to the oldest.
- If a task is unclear, comment the questions on it, move it back to Backlog, and stop.

## Task format
Written in the configured task text language.
- **Title**: verb + outcome
- **Context**: why it matters, links to spec sections
- **Acceptance criteria**: checklist, each item testable
- **Out of scope**: what this task does NOT do
- Tag `needs-design` when it touches architecture, data model, or public API

## Git and GitHub
- Branch: `<task-key>-<short-slug>` (task key as the task-board skill defines it)
- Commits: Conventional Commits, task key in the footer (`Refs: <task-key>`)
- PR title: `[<task-key>] <task title>`; PR body links the task as the
  task-board skill says, lists acceptance criteria as a checklist, and says how it was tested
- Use `gh` for branches and PRs. Never push to the default branch. Never merge.

## Quality gates (before a PR is opened)
- The build, test and lint commands in `## Stack` all pass
- Every acceptance criterion is covered by at least one test
- The change follows `## Architecture` and `## Conventions`, or an ADR explains why not

## Agents
Each agent reads `.devflow/config.md` first, including its own entry under
`## Agent notes`.

| Agent | Reads | Does | Never does |
|---|---|---|---|
| devflow:product-owner | Project, Task manager, Product | Drafts tasks | Writes code, touches the board |
| devflow:architect | Project, Stack, Architecture | Reviews `needs-design` tasks, writes ADRs | Implements features |
| devflow:developer | Stack, Architecture, Conventions | Implements one task with tests | Reviews its own work, touches the board |
| devflow:qa-reviewer | Stack, Architecture, Conventions | Reviews the diff, runs gates | Edits code |
