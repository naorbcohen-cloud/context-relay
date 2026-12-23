---
name: ctx-start
description: Begin a task in a new conversation with only the context it needs, from a saved brief or from a plain description. Use when the user asks to continue or pick up earlier project work.
argument-hint: "[task slug or description]"
---

# Start a task with sufficient context

Request: $ARGUMENTS

If `.context/STATE.md` does not exist, tell the user to run `/context-relay:ctx-init` first and stop. If the state is not already in context, read it.

## Choose the brief
- The request matches a file in `.context/tasks/`: use that brief.
- The request is empty: use the only open task. If several are open, list them and ask which one.
- The request is a new task: build a brief.
  1. Read `.context/MAP.md` and pick the relevant areas.
  2. If the exact files are unclear, send a read-only subagent (Explore) to find them. Ask for paths, function names and one-line reasons, not file contents.
  3. Write the brief to `.context/tasks/<slug>.md` from `.context/TASK.md`, and add it to `STATE.md`.

## Check that it is fresh
Run `git log --oneline <brief commit>..HEAD` and `git status --short`. If files listed in the brief have changed since it was written, trust the code and correct the brief. Without git, check that the listed files and functions still exist.

## Load and go
1. Read what is under "Read first", and nothing else yet.
2. Open anything further only to answer a specific question.
3. State the goal, the check for "done" and the first step in at most five lines. Then start, unless a decision is needed that only the user can make.
4. Set the brief's status to `in progress`.
