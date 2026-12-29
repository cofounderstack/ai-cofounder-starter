# AI Co-Founder Starter

Six skills that turn Claude into a co-founder for the first stretch of a new business: from "I want to build something" to an idea that five real people have confirmed is a problem worth solving.

Claude interviews you once and keeps one shared memory file, `context.md`. From then on it suggests ideas that fit your skills and your network, prepares you for customer conversations, reads your notes afterwards, and tells you plainly when you are not ready to move on.

It is made for people with a job, a few hours a week and no startup background. It works on any Claude plan.

## What to say

- "Run the co-founder setup with me."
- "Give me 15 business ideas that fit me and score them."
- "Write my interview script." Then: "Practice. You play the customer."
- "Here are my notes from seven interviews. What do they say?"
- "Gatekeeper, can I move on?"
- "Update my context."

Talking works better than typing. Use dictation and let your answers be long and messy.

## The six skills

| Skill | What you get | Step |
|---|---|---|
| `cofounder-setup` | A 15-minute interview, then your working instructions and a `context.md` with your founder profile | 0 |
| `idea-scorer` | 15 narrow ideas scored on pain, ability to pay, access, AI fit and content potential, a top 3 and one recommendation in a single sentence | 1 |
| `interview-script` | 12 questions about past behaviour, where to find 10 people to talk to, three short outreach messages, a note template and a practice role-play | 2 |
| `interview-analysis` | Repeated pains with exact quotes, what people pay for today, surprises, words to reuse, and a keep, change or drop verdict | 2 |
| `gatekeeper` | A part-by-part check of the current gate against your evidence, and the smallest actions that close the gap | all |
| `context-keeper` | The updated `context.md` after each session, shown as a short diff first | all |

## How the gates work

Every step ends with a gate. The gatekeeper only accepts evidence: a number, a quote, a date. "People liked it" does not count.

| Step | Gate |
|---|---|
| 0 Setup | Working instructions written, `context.md` saved with your founder profile |
| 1 Problem | One idea written as "I help [who] get [result] without [pain] using AI" |
| 2 Validate | At least 5 people described the same pain in their own words, and 20 waitlist emails or 1 deposit |
| 3 Offer | The offer fits in one sentence and at least 3 people from the audience called the price "fine" or "cheap" |
| 4 MVP | At least 1 real customer used it and got the promised result |
| 5 Landing page | Live, fast on a phone, understood in 5 seconds by 5 test users, form tested end to end |
| 6 Traffic | 100 page visits from one channel, plus 30 videos with one over 5,000 views or one ad test judged against its stop rule |
| 7 Sell | First paying customer, and you can name the weakest step of the funnel |
| 8 Rhythm | Two weekly reviews in a row, one repeated task turned into a skill, `context.md` up to date |

The starter has a skill for each of Steps 0 to 2. The gatekeeper checks all nine gates and helps with the later steps in plain conversation.

## A short example

Lena is a made-up physiotherapist. She illustrates the method. She is not a real case or a result.

> **Step 2 gate check for Lena**
> - Met: 5 or more people describe the same pain. 6 of 7 interviews, for example "I do these at 10 pm after the kids are asleep."
> - Not met: 20 waitlist emails. 11 so far.
> - No evidence: a deposit. Nothing in context.md.
>
> **Not yet.** Smallest actions: share the waitlist page in the second physio group (20 minutes), then ask the 3 most eager interviewees for a €10 founding deposit. Want me to write that message now?

## Install

**Claude (web, desktop, Cowork).** Download `cofounder-stack-starter.zip` from this repository's Releases page. In Claude, open Plugins, choose Add, then Upload plugin, and pick the file. In older layouts the same menu is under Customize. Code execution and file creation must be on under Settings, Capabilities.

**Claude Code.**

```
/plugin marketplace add cofounderstack/ai-cofounder-starter
/plugin install cofounder-stack-starter@cofounder-stack
```

**Other agents that read Agent Skills.** Copy the folders inside `skills/` into your agent's skills folder.

Then start a chat and say "Run the co-founder setup with me." In Claude on the web, do this inside a project so that `context.md` stays with your business.

## If something does not work

- **A skill does not start.** Name it: "Use the idea-scorer skill."
- **Claude has forgotten where you are.** Say "Read context.md and tell me where we are." If the file is missing, run the setup again.
- **Nothing was saved.** In a chat without file creation, Claude shows `context.md` instead of saving it. Add it to your project's files yourself.

## What this plugin does and does not do

It is six plain instruction files. It contains no code, runs no scripts and connects to no service. The skills ask about your work, skills and goals, read the interview notes you give them, and save a summary in `context.md` in your own folder or Claude project. We do not receive any of it. See the [Privacy](https://github.com/cofounderstack/ai-cofounder-starter/blob/main/PRIVACY.md) page.

It teaches a process. It is not legal, tax or financial advice, and it is not a promise of income.

## The full system

This starter is the first part of the AI Co-Founder System. The full system continues through all nine steps with 50 skills (offer, pricing, MVP, landing page, emails, traffic, sales, weekly review), a written module for each step, templates and a tracker: [cofounderstack.com/system](https://cofounderstack.com/system?utm_source=starter)

There is also a free 29-page playbook of the whole path: [cofounderstack.com](https://cofounderstack.com/?utm_source=starter&utm_campaign=starter_readme)

## Support and license

Questions and bug reports: open an issue here or write to hello@cofounderstack.com.

MIT license. Made by Cofounder Stack. Not affiliated with Anthropic. Claude is a trademark of Anthropic.
