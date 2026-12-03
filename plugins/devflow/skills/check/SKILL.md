---
name: check
description: Check this repository's devflow config - missing fields, unknown values, and whether the task manager, gh and the build/test commands actually work.
disable-model-invocation: true
---

Check the devflow config in this repository. Change nothing; only report.

1. Load the devflow:config-template and devflow:task-board skills.
2. Read `.devflow/config.md`. If it does not exist, say so and suggest
   `/devflow:start` (template to fill in) or `/devflow:setup` (guided interview).
3. Check, and report each line as ✅ / ❌ / ⚠️:
   - **Placeholders**: every `<...>` still left, by section and field.
   - **Required fields** filled (see the template's rules).
   - **Task manager**: Tool is one of the supported values; the location is
     reachable with the connected integration; every mapped status exists there.
   - **GitHub**: `gh auth status` is logged in and the repo has a remote.
   - **Commands**: run the build command, then the test command, and report
     whether they succeed (summarize output; don't dump it).
   - **Architecture**: if Layout names projects or folders, do they exist?
     If they don't yet, that's ⚠️, not ❌ (new project).
   - **CLAUDE.md** has the devflow pointer section.
4. End with one line: "Ready: run `/devflow:plan`" or "Not ready: fix the ❌ items above".
