---
name: side-quest
description: Run a task that is separate from the main direction of the current chat in a background agent, keep its result on hold, and show it only when Mehdi asks for it by its keyword. Activated when Mehdi types /side-quest (or /sq) followed by a task, or /side-quest result, list or drop.
---

# /side-quest: separate tasks in the background

Mehdi types `/side-quest <task>` (short form `/sq <task>`) when he wants something done that is **not** part of what the chat is working on right now. The main chat keeps its direction. The side task runs in a background agent, and its result waits until he asks for it.

## Commands

| Mehdi types | What Claude does |
|---|---|
| `/sq <task>` | starts a side quest in the background, gives it a keyword, and goes straight back to the main task |
| `/sq list` | shows every side quest: keyword, one-line task, and status (running / ready / delivered) |
| `/sq result <keyword>` (or `/sq <keyword>`) | shows the full result of that side quest |
| `/sq drop <keyword>` | stops it if it's still running, and forgets it |

## 1. Starting a side quest: `/sq <task>`

1. **Give it a keyword.** Make it short, lower-case and unique in this chat: `sq-` plus 1–2 words from the task, like `sq-redis-aof` or `sq-hamza-merge`. If the keyword is already used, add `-2`.
2. **Spawn a background agent** with the Agent tool. In its prompt:
   - write the task fully and on its own, because the agent starts with no memory of the chat. Include the paths, branch, URLs and constraints it needs.
   - repeat the standing rules that apply: never `git add`, `commit` or `push`; never print secrets or `.env` values; for code in Mehdi's own study code, investigate and explain rather than edit, unless the task says to change files; work only on what the task says.
   - ask for a report that starts with a one-line verdict, then the findings, the evidence (commands run, files and lines) and the next action.
   - for a read-only task (check, compare, explain), say "do not change any files".
3. **Reply in one or two lines only:** `🧭 Side quest sq-<keyword> started: <task in a few words>. Ask with /sq result sq-<keyword>.` Then continue the main task in the same reply if one was waiting.
4. **Don't wait for it**, and don't mention it again unprompted except as described in section 2.

## 2. When the agent finishes

- **Hold the result.** Don't paste it into the chat on your own, and don't let it change the main task.
- At the end of the next normal reply, add one line: `🧭 sq-<keyword> is ready (/sq result sq-<keyword>).` Do this once per side quest.
- Exception: if the result shows something urgent for the main work (data loss, a security problem, a broken build the main task depends on), say it in one line right away, and still keep the details for `/sq result`.
- If the agent failed or got stuck, mark it `failed` and say so in that same one line.

## 3. Showing a result: `/sq result <keyword>`

- Show the agent's report, shaped by the normal answer rules (ADHD format, Simple English / Technical, short mode if it's on).
- Report it faithfully. Say clearly what the agent verified and what it only assumed, and never add findings it didn't make.
- Mark that side quest `delivered`. It can be shown again later.
- If it's still running, answer `⏳ sq-<keyword> is still running`, and never guess its result.

## 4. Keeping track

- Keep a small list in the chat's memory: keyword, task, the agent's id, and status.
- `/sq list` prints it as a table. If there are none, say `No side quests in this chat.`
- To ask the agent a follow-up about its own result, use SendMessage with its id instead of starting a new one.

## Rules

- A side quest never replaces or redirects the main task. After answering a `/sq` command, go back to where the main work was.
- One agent per side quest. Don't split one side quest into several agents unless Mehdi asks.
- Actions with effects outside the computer (posting on GitHub, sending messages, merging, deleting) are not done by a side-quest agent. It can prepare them, and Mehdi decides in the main chat.
- It stacks with the other modes (`/short`, `/pseudo on`, `/ask on`, …). Under `/ask on` the agent must also be read-only.
- It's a per-conversation list. A new chat starts with no side quests.
