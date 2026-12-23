# Context Relay

<div dir="rtl">

כלי חינמי ל-Claude. במקום להמשיך שיחה אחת בלי סוף, סוגרים אותה, ושיחה חדשה ממשיכה עם מה שהמשימה צריכה בלבד.

## התקנה ב-Claude Code

מריצים במסוף, ואז פותחים שיחה חדשה:

</div>

```
claude plugin marketplace add naorbcohen-cloud/context-relay
claude plugin install context-relay@context-relay-marketplace
```

<div dir="rtl">

## התקנה ב-Claude הרגיל

באתר או באפליקציה למחשב: Plugins, אחר כך Add, אחר כך Add marketplace, ומדביקים את כתובת המאגר הזה. אחר כך מוסיפים את context-relay.

## שימוש

</div>

| Where | Command | When |
|---|---|---|
| Claude Code | `/context-relay:ctx-init` | Once per project |
| Claude Code | `/context-relay:ctx-handoff <next task>` | End of a conversation |
| Claude Code | `/context-relay:ctx-start <task>` | Start of a new one |
| Regular chat | "Write a handoff for a new chat" | End of a long chat |

## English

A free tool for Claude. Instead of one endless conversation, close it and let a new one continue with only the context its task needs. Install with the two commands above, or in Claude on web or desktop through Plugins > Add > Add marketplace.

In a project it creates a `.context/` folder and adds a short block to `CLAUDE.md`. It contains Markdown instructions only: no hooks and no scripts. The size limits are instructions to Claude, not hard blocks.

Do not put passwords or private data in `.context/`, especially in a public repository.
