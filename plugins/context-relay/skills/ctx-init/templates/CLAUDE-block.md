
## Context relay

@.context/STATE.md

- The state above is already loaded. Do not scan the codebase to orient yourself.
- To find code, read `.context/MAP.md` first, then open only the files the task needs.
- Read `.context/DECISIONS.md` before changing architecture or reversing an earlier choice.
- For broad searches, use a read-only subagent and take back conclusions, not file contents.
- If these files contradict the code, the code wins. Fix the file and mention it.
- When a milestone is finished, update `.context/STATE.md` right away, so an interrupted conversation loses little.
- When the task is done, or the topic changes to an unrelated task, suggest `/context-relay:ctx-handoff` and a new conversation.
