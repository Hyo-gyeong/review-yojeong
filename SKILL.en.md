---
name: review-yojeong
description: Collects what the user did not know (questions), errors found in logs with their fixes, and code comments the user wrote themselves, then records them in REVIEW.md as "what to review and remember today". Use when the user asks for a daily review, such as "summarize what I learned today", "make a mistake note", "review my errors", or "wrong-answer notebook". Do not use for ordinary coding questions or plain summaries.
---

# Review-yojeong (Review Fairy)

Gather what blocked you today and how you fixed it, then turn it into a review note you can still understand tomorrow.

## When to use

- The user asks to review, summarize mistakes, or wrap up what they learned today
- The user wants to leave "things to remember" at the end of a work session

Do not use for general questions, code explanations, or plain summary requests.

## Collection scope depends on permissions

What you can read depends on what the user allowed. Collect only up to **the highest level that actually works right now**.

| Level | Permission needed | How to collect |
|---|---|---|
| 0. Conversation only | No tool permission, or the user does not want files read | Use only the current conversation and logs the user pastes. |
| 1. Read files | Read, Glob, Grep | Find and read log files inside the task directory. |
| 2. Run commands | Bash or PowerShell | Check `git diff` and the tail of logs with read-only commands. |
| 3. Named paths | Reading outside the task directory is allowed | Read extra paths outside it **only if the user named them**. |

State the level in one line at the start. Example: `Collection scope this time: level 2 (run commands)`.

### How to find out the permission level

- Do not try to guess permissions in advance. Start with the lightest read. If it is denied, drop one level.
- Never retry a denied read the same way. Never work around it with another tool. Never ask the user to turn off permission checks.
- Tell the user what you could not read. Example: `I could not read logs/train.log because of permissions. Please paste its content or allow reading it.`

### Collecting questions (all levels)

Pick out questions the user asked because they did not know something or were stuck. Skip plain instructions such as "create a file".

### Collecting errors and fixes

1. **Decide where the logs are**
   - Use the path the user gave. If none, ask.
   - At level 1 or higher, use Glob in the task directory to find `*.log`, `logs/`, `*.err`, `nohup.out`, `output.txt`. Prefer files modified today.
2. **Find the error lines** (level 1 or higher)
   - Use Grep for `Error|Exception|Traceback|FAILED|Failed|CRITICAL|fatal` and keep 5 lines of context before and after.
   - For large files, read only the last 200 lines. At level 2 use read-only commands:
     - bash: `tail -n 200 <file>`
     - PowerShell: `Get-Content <file> -Tail 200`
3. **Pair each error with its fix**
   - Find the point in the conversation or in `git diff` where the same error went away. Write "error → cause → fix".
   - If there is no pair, mark it "fix needs confirmation".
4. **When logs cannot be read (level 0)**: ask the user to paste the error messages. Use only what they paste and errors seen in the conversation.

### Collecting comments the user wrote (level 2 or higher)

1. From `git diff -U0` and `git diff --cached -U0`, take added lines (`+`) that are comments (`#`, `//`, `/* */`) as candidates.
2. You cannot tell whether the user or an AI wrote a comment. Show the candidate list and record only the ones the user confirms.
3. If it is not a git repository or running commands is denied, skip this. At levels 0 and 1, accept only comments the user pastes.

### What not to read

Even with permission, do not read:

- Secret files such as `.env`, `*.key`, `*.pem`, `credentials*`, `secrets*`
- Paths outside the task directory that the user did not name
- Conversation history files (for example Claude Code session records), unless the user gives the location and asks for it. Location and format are [needs confirmation].

## Output: REVIEW.md

Add a section headed with today's date (`## YYYY-MM-DD`) at the top of `REVIEW.md` in the task directory. Create the file if missing. If it exists, keep the old content and add to it.

Write each section in this order:

- **Collection scope**: the level used, what you read, what you could not read
- **What I did not know**: the question and the key answer in one or two lines
- **Errors and fixes**: one error message line, the cause, the fix
- **Comments I wrote**: confirmed comments and the concept each one points to
- **Top 3–5 things to remember today**: the most important points above
- **Self-check questions**: 2–3 questions to answer tomorrow

## Rules

- If an item has no material, write "None". Do not invent content.
- Mark unverified facts with **[needs confirmation]**.
- Never write `.env` values, API keys, tokens, or passwords into `REVIEW.md`. Mask them as `***` if they appear in logs.
- Explain concepts from first principles, in short and clear sentences.
- Do not run `git add`, `git commit`, or `git push`. Commit only when the user asks.
- Use read-only commands only. Do not delete files, install packages, or send data over the network.
- Write in English by default. If the user writes in another language, answer in that language. Keep code, commands, and error messages verbatim.
