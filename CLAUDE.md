# Agent Baseline

> **Setup:** Copy this file as-is. Fill in the `[FILL]` sections for your project.
> Context files are in `context/` — agents load them on demand, not automatically.

## Project

- **Service:** [FILL — e.g., "AI digital wardrobe app for 에이클로젯"]
- **Stack:** [FILL — e.g., "Go 1.23 + Echo, PostgreSQL, Redis"]
- **Main repo path:** [FILL — e.g., `/Users/name/workspace/my-project`]

## Communication

- Chat: **[FILL — Korean / English]**
- Code and comments: English
- Responses: concise and direct — no trailing summaries, no preamble

## Key Commands

| Command | When to run |
|---|---|
| `[FILL]` | [FILL] |

Full reference: `docs/commands.md` (if exists)

## Boundaries

✅ **Always:**
- Read a file before editing it
- Prefer targeted search (Glob/Grep) over broad exploration
- Stage only by explicit path (`git add path/to/file`)
- After any non-trivial change, output **변경 요약** + **사람이 확인해야 할 것**

⚠️ **Ask first:**
- Destructive git operations (force push, `reset --hard`, `checkout .`)
- Dropping or altering database tables/schemas
- Any change outside the explicit scope of the current task

🚫 **Never:**
- `git add .` or `git add -A`
- Skip pre-commit hooks (`--no-verify`)
- Apply a fix without explaining the root cause first
- Commit secrets, API keys, or credentials

## Defensive AI Output (required after every non-trivial task)

```
## 변경 요약
- {file}: {what changed and why}

## 사람이 확인해야 할 것
- [ ] {specific thing to review}
- [ ] {assumption that could be wrong}
```

## Context Files (load when needed)

| File | When to read |
|---|---|
| `context/service.md` | Need to understand the product/business |
| `context/domains.md` | Need domain concepts or terminology |
| `context/personas.md` | Need to understand who uses the product |

## Skills

| Trigger | What it does |
|---|---|
| `/commit` | staged diff → commit message |
| `/pr-draft` | branch diff → PR title + body |
| `/debug` | error/stacktrace → root cause + fix |
| `/issue-draft` | PRD/meeting notes → structured GitHub issue |
