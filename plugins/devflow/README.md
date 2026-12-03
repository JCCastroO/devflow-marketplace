# devflow

A Claude Code plugin that runs development from a task board: a brainstorm
becomes tasks, each approved task becomes a branch, tested code and a GitHub
pull request, and the task moves across the board as it goes. Four agents split
the work: product owner, architect, developer and QA reviewer. Each project
configures its own task manager, stack, architecture and patterns.

## Requirements
- A task manager connected to Claude Code: ClickUp, Jira, GitHub Issues or Azure Boards
- GitHub CLI logged in (`gh auth login`)

## Use
1. Configure the repository once, either way:
   - `/devflow:start` writes a commented template to `.devflow/config.md` for you
     to fill in by hand, then `/devflow:check` tells you what is missing or broken.
   - `/devflow:setup` interviews you and fills it in.
2. `/devflow:plan <brainstorm>` creates tasks in Backlog.
3. You move the tasks you approve to Ready.
4. `/devflow:next-task` takes the top Ready task to an open PR in In Review.
5. You review and merge, then move the task to Done.

To change one part later: `/devflow:setup architecture` (or task-manager,
product, stack, conventions, agents). You can also edit `.devflow/config.md`
by hand. See `examples/` for a filled-in config.
