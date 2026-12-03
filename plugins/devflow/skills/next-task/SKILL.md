---
name: next-task
description: Take the top Ready task from the configured task manager to an open pull request.
disable-model-invocation: true
argument-hint: "[optional task key to force a specific task]"
---

Task override: $ARGUMENTS

First load the devflow:workflow-rules and devflow:task-board skills and read
`.devflow/config.md`.

1. **Pick.** If a task key was given, use it (it must be in Ready). Otherwise
   `list(Ready)` and take the first. If Ready is empty, say so and stop.
2. **Check.** If acceptance criteria are missing or unclear, comment the
   questions, move the task back to **Backlog**, and stop.
3. **Start.** Move the task to **In Progress**. Create the branch from an
   up-to-date default branch.
4. **Build.** Use the **devflow:developer** subagent with the full task text,
   architect comments and relevant ADRs. It reads the config itself.
5. **Review.** Use the **devflow:qa-reviewer** subagent with the task text and the
   diff (`git diff <default-branch>...HEAD`).
   - On `CHANGES REQUESTED`, send the findings to the developer subagent and
     repeat steps 4–5. Maximum 3 rounds.
   - Still failing after 3 rounds: comment the findings on the task, leave it in
     In Progress, push the branch, and stop.
6. **Ship.** Push and open the PR with `gh pr create`, linking the task as the
   task-board skill says. Paste the QA summary into the PR body.
7. **Close the loop.** Comment the PR URL on the task and move it to
   **In Review**. Do not merge.
8. Report in 3 lines: task, PR link, what the human reviewer should look at first.
