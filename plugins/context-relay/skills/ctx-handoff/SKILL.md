---
name: ctx-handoff
description: Close the current conversation by saving project state and writing a brief for the next task. Use when the user says they are wrapping up, moving to a new conversation or handing off.
argument-hint: "[next task, optional]"
---

# Hand off to the next conversation

Next task, if given: $ARGUMENTS

If `.context/STATE.md` does not exist, tell the user to run `/context-relay:ctx-init` first and stop.

The next agent sees the project files and nothing from this conversation. Write for that reader.

1. Check what is true: run `git status --short`, `git diff --stat` and `git rev-parse --short HEAD`. If this is not a git project, use the files changed in this conversation. Never claim something works unless it was checked. Write `not tested` instead.
2. Rewrite `.context/STATE.md` in 60 lines or fewer. Remove what is no longer true. Record uncommitted work under "In progress".
3. Add to `.context/DECISIONS.md` only choices with a reason and approaches that failed.
4. Update `.context/MAP.md` only if structure, entry points or commands changed.
5. Update the brief of the task worked on. If the task is finished, move anything lasting to the files above, then remove its line from `STATE.md` and set the brief's status to `done`.
6. Write the next brief in `.context/tasks/<slug>.md`, using `.context/TASK.md` as the template:
   - Use the task given above. If none was given, use the unfinished work. If there is neither, skip this step and say so.
   - "Read first" holds the smallest set that allows a correct start, usually 2 to 6 entries. Name functions or sections, since line numbers go stale.
   - Test every entry: would the next agent make a mistake without it? If not, cut it.
   - Test the whole brief: could an agent with no history start now without asking? If not, add what is missing.
   - Do not paste code that can be read from its file.
7. Add the brief to "Tasks" in `STATE.md`.
8. Reply with three things only: what was saved, anything unverified or uncommitted, and the line to type in the new conversation: `/context-relay:ctx-start <slug>`.

Never write passwords, API keys, tokens or personal data into these files. Do not commit unless asked.
