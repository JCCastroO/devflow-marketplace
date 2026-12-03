---
name: setup
description: Configure devflow for the current repository - task manager, stack, architecture, patterns and per-agent notes. Run once per repo, or again with a section name to change one part.
disable-model-invocation: true
argument-hint: "[section to change: task-manager | product | stack | architecture | conventions | agents]"
---

Configure devflow for this repository through a guided interview. Input: $ARGUMENTS

Load the devflow:config-template skill first. (For a blank template to fill
in by hand instead, the user can run `/devflow:start`.)

The project configuration lives in `.devflow/config.md` at the repository root.
Every devflow agent and command reads it. It is committed with the code, so the
whole team shares it.

## If a section name was given and the file exists
Re-ask only the questions for that section, show the diff, and update just that
section. Keep everything else unchanged.

## Otherwise: full setup

1. **Look before asking.** Read what already exists: `README.md`, `CLAUDE.md`,
   `docs/`, existing ADRs, solution/project files, `package.json`,
   `pyproject.toml`, `go.mod`, `pom.xml`, the folder layout, test projects, CI
   files. Pre-fill every answer you can infer and mark it as inferred.
2. **Interview the user** with short multiple-choice questions (always allow a
   custom answer), one topic at a time, skipping anything already certain:
   - **Task manager**: ClickUp, Jira, GitHub Issues, Azure Boards. Then where
     (list / project key / repo + project / org + project + area path) and how
     its status names map to devflow's five stages.
   - **Language for task text**: e.g. English or Portuguese.
   - **Stack**: language and version, frameworks, database, messaging, test
     framework, and the build / test / lint commands.
   - **Architecture style**: Clean Architecture, Hexagonal (ports & adapters),
     Vertical Slice, Layered (N-tier), Modular monolith, Microservices, or other.
     Then the module/layer layout and the dependency rule.
   - **Patterns to use** (e.g. CQRS, Mediator, Repository, Result type instead of
     exceptions, DDD aggregates, Outbox) and **patterns to avoid**.
   - **Conventions**: naming, error handling, logging, API style, anything else.
   - **Agent notes**: anything extra each agent should always do or never do.
3. **Check the task manager is reachable** using the devflow:task-board skill
   (list the configured location and its statuses). If a status is missing,
   tell the user which ones to add. Do not change the board yourself.
4. **Write `.devflow/config.md`** from the config template, filled in, keeping
   its comments. If the file exists (e.g. from `/devflow:start`), keep what the
   user already wrote and ask only about the `<...>` placeholders left.
5. **Add the devflow pointer section** to the root `CLAUDE.md`.
6. Check `gh auth status`; if not logged in, tell the user to run `gh auth login`.
7. Show a 6-line summary of the config and say the next step is `/devflow:plan`.
