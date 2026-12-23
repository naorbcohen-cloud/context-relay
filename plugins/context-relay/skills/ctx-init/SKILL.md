---
name: ctx-init
description: Set up the .context/ relay system in the current project so work can move between conversations without rereading the codebase. Run once per project.
disable-model-invocation: true
---

# Set up the context relay

Goal: a small set of files that lets a brand-new conversation start any task with sufficient context, no more and no less.

1. If `.context/STATE.md` already exists, stop. Report what is there and ask whether to refresh it. Never overwrite it silently.
2. Copy the four files in `${CLAUDE_SKILL_DIR}/templates/` that belong in `.context/`: `STATE.md`, `MAP.md`, `DECISIONS.md`, `TASK.md`. Create an empty folder `.context/tasks/`.
3. Add the contents of `${CLAUDE_SKILL_DIR}/templates/CLAUDE-block.md` to the end of the project's root `CLAUDE.md`. Create that file if it is missing. If the project uses `AGENTS.md` and has no `CLAUDE.md`, put `@AGENTS.md` on the first line of the new `CLAUDE.md`, so those instructions keep loading. Leave existing content untouched, and do not add the block twice.
4. Fill in `MAP.md`:
   - Use a read-only subagent (Explore) to survey the project, so the file contents stay out of this conversation. Ask it for conclusions only: areas, entry points, how areas connect, how to run and test.
   - Skip dependencies, build output, generated files, media and lock files.
   - Describe areas, not every file. Mark anything not verified as `(unverified)`.
5. Fill in `STATE.md` from what the project shows and what the user has said. Do not invent history, goals or decisions. Write `unknown` and ask the user about the one or two gaps that matter most.
6. Leave `DECISIONS.md` empty unless a decision and its reason are documented somewhere.
7. Report the files created and anything marked unverified. Do not commit unless asked.

Never copy passwords, API keys, tokens or personal data into these files. Name where a secret is configured, not its value.
