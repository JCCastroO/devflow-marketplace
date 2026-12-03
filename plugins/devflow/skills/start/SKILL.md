---
name: start
description: Create a devflow config template in this repository for you to fill in by hand. No questions asked.
disable-model-invocation: true
---

Create the devflow config template in this repository. Do not interview the user.

1. Load the devflow:config-template skill.
2. If `.devflow/config.md` already exists, do not overwrite it. Say so and
   suggest `/devflow:check` to see what is still missing, or `/devflow:setup`
   for a guided interview.
3. Pre-fill only what is certain from the repository, and leave every other
   field as its `<...>` placeholder:
   - Name: the repo folder name
   - Default branch: from `git symbolic-ref refs/remotes/origin/HEAD`, else `main`
   - Stack language, frameworks, test framework and build/test/lint commands,
     only when the project files make them unambiguous (e.g. a `.slnx` with
     `net10.0` projects and an xUnit test project; `package.json` scripts)
     Nothing else: no guesses about architecture, patterns or task manager.
4. Write `.devflow/config.md` from the template, keeping all `<!-- -->` comments.
5. Add the devflow pointer section to the root `CLAUDE.md`.
6. Reply in at most 5 lines: the file was created, which fields were pre-filled,
   how many placeholders are left, and "fill it in, then run `/devflow:check`".
