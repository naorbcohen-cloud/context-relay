# Context Relay

Gives Claude a short project notebook that it keeps by itself, so a new conversation continues where the last one stopped. Install it, work as usual, and write "continue" in the next conversation.

A hook loads `hooks/notebook.md` when a conversation starts. The notebook is `.context/STATE.md` in your project.

Optional skills: `ctx-init`, `ctx-handoff` and `ctx-start` for large projects, and `ctx-chat` for regular chats. Never store passwords in `.context/`.
