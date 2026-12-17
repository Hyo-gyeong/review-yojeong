# Review-yojeong (Review Fairy)

[한국어](README.md) | English

A Claude Code skill that collects **what you did not know (your questions)**, **errors from your logs and how you fixed them**, and **code comments you wrote yourself**, then turns them into "what to review and remember today". Results pile up by date in `REVIEW.md`.

("Review-yojeong" means "review fairy" in Korean.)

## Why

When you study or code, you often solve a problem and then get stuck on the same thing the next day. The fix is scattered across the conversation, terminal logs, and code comments. Review-yojeong scans these three places at once and builds a one-day wrong-answer notebook.

## Install

There are two ways. Pick one.

### Option 1. Claude Code plugin marketplace

Type this inside Claude Code.

```
/plugin marketplace add Hyo-gyeong/review-yojeong
/plugin install review-yojeong@review-yojeong-marketplace
```

On Claude Code 2.1.275 or later, one line also works.

```
/plugin install review-yojeong --marketplace Hyo-gyeong/review-yojeong
```

### Option 2. npx skills

```bash
npx skills add Hyo-gyeong/review-yojeong
```

| Goal | Command |
|---|---|
| Install for the current project only | `npx skills add Hyo-gyeong/review-yojeong -p` |
| Install for all projects (global) | `npx skills add Hyo-gyeong/review-yojeong -g` |
| Install for Claude Code only | `npx skills add Hyo-gyeong/review-yojeong -a claude-code` |
| List the skill without installing | `npx skills add Hyo-gyeong/review-yojeong -l` |

Start a new session after installing so the skill is picked up.

## Usage

Say something like this in Claude Code:

- `Summarize what I learned today`
- `Make a mistake note`
- `Review my errors from today`
- `Wrong-answer notebook, please`

If you have a log file, give its path:

```
Summarize what I learned today. The log is at logs/train.log.
```

The installed `SKILL.md` is Korean and triggers on Korean phrases. To use the English skill, replace the installed `SKILL.md` with the content of `SKILL.en.md`. The installer only recognizes `SKILL.md` as a skill.

## Example

### Input (what happened today)

- Your question: "Why should `.env` go in `.gitignore`?"
- Log: `ModuleNotFoundError: No module named 'dotenv'` → fixed with `pip install python-dotenv`
- Your comment: `# Read the key from an environment variable, never hard-code it`

### Output (`REVIEW.md`)

```markdown
## 2026-12-17

### Collection scope
- Level 2 (run commands). Read: conversation, logs/train.log, git diff. Could not read: none.

### What I did not know
- Why `.env` goes in `.gitignore`: once a secret key is committed, it stays in git history even if you delete it.

### Errors and fixes
- Error: `ModuleNotFoundError: No module named 'dotenv'`
  - Cause: the package name (`python-dotenv`) differs from the import name (`dotenv`).
  - Fix: `pip install python-dotenv`

### Comments I wrote
- `# Read the key from an environment variable, never hard-code it` → keep secrets out of code

### Top things to remember today
1. Keep secret keys in `.env` and add it to `.gitignore`.
2. A pip package name and its import name can differ.

### Self-check questions
- What goes wrong if you commit a key by mistake?
- Why do the install name and import name of `python-dotenv` differ?
```

## How it works

1. **Collect**: questions from the conversation, errors and fixes from logs and terminal output, added comment lines from `git diff`.
2. **Confirm**: it cannot tell who wrote a comment, so it shows a candidate list and records only the ones you wrote.
3. **Record**: it adds today's section at the top of `REVIEW.md` and keeps the old content.

## How logs are collected, by permission

Review-yojeong reads **only as far as you allowed**. It states the level in one line at the start, for example `Collection scope this time: level 2 (run commands)`, and `REVIEW.md` also lists what it read and what it could not.

| Level | Permission needed | How it collects |
|---|---|---|
| 0. Conversation only | No tool permission | Uses only the conversation and logs you paste. |
| 1. Read files | Read, Glob, Grep | Finds `*.log`, `logs/`, `*.err`, `nohup.out`, `output.txt` in the task directory and reads files modified today first. Looks at lines such as `Error`, `Exception`, `Traceback`, `FAILED` with 5 lines of context. |
| 2. Run commands | Bash or PowerShell | Uses read-only commands: `git diff -U0`, `git diff --cached -U0`, and the last 200 lines of logs (`tail -n 200 <file>` or `Get-Content <file> -Tail 200`). |
| 3. Named paths | Reading outside the task directory is allowed | Reads extra paths outside it **only if you named them**. |

### If permissions are missing

- It does not ask about permissions in advance. It tries the lightest read first and drops one level if denied.
- It does not work around a denial with another tool, and it never asks you to turn off permission checks.
- It tells you what it could not read. In that case, paste the error messages.

### What it never reads, even with permission

- Secret files such as `.env`, `*.key`, `*.pem`, `credentials*`, `secrets*`
- Paths outside the task directory that you did not name
- Conversation history files (for example Claude Code session records), unless you give the location and ask. Location and format are [needs confirmation].

### Permission example

You control what is allowed in Claude Code's `settings.json`. This example allows reading logs and `git diff` only. Check the Claude Code docs for the exact rule syntax. [needs confirmation]

```json
{
  "permissions": {
    "allow": ["Read(./logs/**)", "Bash(git diff:*)", "Bash(tail:*)"]
  }
}
```

## Folder structure

```
review-yojeong/
├── SKILL.md       # the skill, Korean (the installed file)
├── SKILL.en.md    # English version of the skill (reference, not installed)
├── README.md      # Korean README
└── README.en.md   # this document
```

## Privacy and key protection

- `.env` values, API keys, tokens, and passwords are never written to `REVIEW.md`. If they appear in logs, they are masked as `***`.
- The skill does not run `git add`, `git commit`, or `git push`.
- Still, skim `REVIEW.md` before you put it in a public repository.

## Update and remove

```bash
npx skills update                     # update all installed skills
npx skills remove review-yojeong     # remove
```

## Limits

- Items without material are written as "None". Nothing is invented.
- You must confirm which comments you wrote yourself.
- Outside a git repository, comment collection is skipped.
- If it does not know the log path, it asks.
- Without read permission, you need to paste the logs.

## License

[MIT](LICENSE) © 2026 Hyo-gyeong
