# Context Relay

<div dir="rtl">

Claude שוכח הכול כשפותחים שיחה חדשה. התוסף הזה נותן לו **פנקס**: הוא רושם בו לבד איפה עצרתם, ובשיחה הבאה ממשיך משם.

חינם, בלי פקודות לזכור.

## התקנה ב-Claude Code

מדביקים במסוף, פעם אחת:

</div>

```
claude plugin marketplace add naorbcohen-cloud/context-relay
claude plugin install context-relay@context-relay-marketplace
```

<div dir="rtl">

## שימוש

1. פותחים שיחה חדשה ועובדים כרגיל.
2. כש-Claude אומר שאפשר לפתוח שיחה חדשה, פותחים אחת באותו פרויקט.
3. כותבים: **תמשיך**.

## ב-Claude הרגיל

שם אין פנקס אוטומטי. באתר או באפליקציה למחשב נכנסים ל-Plugins, אחר כך Add, אחר כך Add marketplace, ומדביקים את כתובת הדף הזה. בסוף שיחה ארוכה כותבים "תכתוב תקציר לשיחה חדשה", ומדביקים אותו בשיחה הבאה.

</div>

## English

Claude forgets everything when you open a new conversation. This free plugin gives it a **notebook**: it writes down where you stopped, and the next conversation continues from there.

1. Install with the two commands above, once.
2. Open a new conversation and work as usual.
3. When Claude says you can open a new conversation, open one in the same project and write "continue".

In regular Claude there is no automatic notebook. Add this page's address through Plugins > Add > Add marketplace, then ask for "a handoff for a new chat" at the end of a long chat.

### Good to know

- The notebook is the file `.context/STATE.md` in your project. You can read, edit or delete it.
- When a conversation starts, the plugin shows Claude one short text file with these instructions. The plugin itself sends nothing anywhere.
- These are instructions, so Claude can sometimes forget to update. Write "save where we are".
- Do not keep passwords in the notebook, especially in a public repository.
- Optional commands for large projects: `/context-relay:ctx-init`, `/context-relay:ctx-handoff`, `/context-relay:ctx-start`.
