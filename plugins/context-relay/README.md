# Context Relay

Moves work between Claude conversations with only the context the next task needs.

- `ctx-init`: set up a `.context/` folder in a project, once
- `ctx-handoff`: save the state and write a brief for the next conversation
- `ctx-start`: start a task from a brief, reading only the files it names
- `ctx-chat`: write or continue from a brief in a regular chat, without project files

Markdown instructions only: no hooks, scripts or accounts needed. Never store passwords in `.context/`.
