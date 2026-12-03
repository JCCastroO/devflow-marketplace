---
name: plan
description: Turn a brainstorm into tasks in the Backlog stage of the configured task manager.
disable-model-invocation: true
argument-hint: <brainstorm text, notes, or path to a spec file>
---

Input: $ARGUMENTS

First load the devflow:workflow-rules and devflow:task-board skills and read
`.devflow/config.md`.

1. Use the **devflow:product-owner** subagent to split the input into tasks.
   Pass it the input; it reads the config itself.
2. For every task tagged `needs-design`, use the **devflow:architect** subagent to
   review it. The architect may split the task, add technical acceptance
   criteria, or write an ADR.
3. Create the tasks with the task-board `create` operation at stage **Backlog**,
   ordered by dependency (foundations first). Add the `needs-design` tag where
   set, and the architect's notes as a comment.
4. Do NOT move anything to Ready.
5. Finish with a short table: task, tag, estimated size, dependencies. Then list
   open questions the human must answer before approving.
