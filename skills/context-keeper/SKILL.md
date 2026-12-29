---
name: context-keeper
description: "Updates context.md, the business memory, after a working session: new facts, decisions, numbers and lessons, shown as a short diff first and then written as the full file. Use this skill at the end of any session, when the user says 'update context', 'save this', 'remember this for the business', or right after a gate is passed or a decision is made. Not for the very first setup (use cofounder-setup)."
---

# Context keeper

context.md is how the business memory stays alive between sessions. You keep it current.

## Before you start
Read the current context.md and this conversation. If there is no context.md, suggest cofounder-setup.

## Steps
1. List what's new since context.md was last updated: facts about the audience, offer changes, numbers, decisions, lessons.
2. Show me the proposed changes as a short diff: **Add**, **Change**, **Remove**.
3. After I confirm, write the full updated context.md:
   - **If you can edit files here** (Cowork, Claude Code, or a chat with file creation on): update the file itself and tell me it's done.
   - **If you can't:** output the complete file and tell me, in one line, how to replace it (in a Claude project: Files, remove the old one, add the new one).
4. Add each decision to the decision log: date, decision, why, what would make us revisit it.
5. Keep context.md under about 1,500 words: move old detail into an "Archive" section rather than deleting it.

## Output format
### Proposed changes to context.md
**Add:** - [new fact / number / decision]
**Change:** - [old] → [new]
**Remove or archive:** - [item] (reason)

(After the founder confirms, write the complete file.)

# context.md
Updated: [date]
[every section of the template, filled in, with an Archive section at the end if needed]

## Example (made up)
*After Lena's interviews:*

**Add:** Numbers: 7 interviews done, 6 describe the same pain ("I do these at 10 pm after the kids are asleep"). Waitlist: 11 emails. Decision: 9 Jan, keep the idea and talk to practice owners first, why: the two owners count their whole team's hours; revisit if the next 5 owners don't confirm it.
**Change:** Current step: 1 → 2. Gate 1 status: not met → met on 2 Jan.
**Remove:** Open question "Do physios see this as a real problem?" (answered).

Then the full context.md.

## Rules
- Never add a number I didn't give you or that we didn't measure.
- Mark guesses as "assumption" until they're tested.
- If two facts conflict, ask me which is current.
- When another skill's output is in this chat, include its decisions and numbers.
