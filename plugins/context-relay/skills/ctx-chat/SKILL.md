---
name: ctx-chat
description: Write a short handoff brief in a regular Claude chat, so a new chat can continue the work without the old history. Use when the user wants to move a long chat to a new one, asks for a handoff, or pastes a brief that starts with CONTEXT BRIEF. In Claude Code projects use ctx-handoff instead.
---

# Move a chat to a new one

Write in the user's language. Keep the heading `CONTEXT BRIEF` in English, since it marks the brief.

## Ending a chat
1. Decide the next task. Use the one the user named, or else the unfinished work.
2. Write one brief in a single code block the user can copy, with these parts:
   - CONTEXT BRIEF: title and date
   - Goal: the result wanted
   - Done when: how to tell it is finished
   - Where it stands: what is finished, what is half done, what was not checked
   - Decisions: each with its reason
   - Failed attempts: what not to repeat
   - Needed files: names the user must attach again, and why each matters
   - Preferences: only those that affect this task
   - First step
3. Include exact text, numbers or names only if the next task depends on them.
4. Test it: could a reader with no history start now without asking? Would removing a line cause a mistake? Fix what is missing and cut what is not needed. Aim for under 400 words.
5. Leave out passwords, keys and personal details the task does not need.
6. Tell the user to paste it into a new chat and attach the needed files.

## Starting from a brief
1. If files it names are missing, ask for them. Do not guess their contents.
2. State the goal and first step in up to three lines, then start.
3. If something in the brief conflicts with the files or the user's message, say so and follow the newer source.
