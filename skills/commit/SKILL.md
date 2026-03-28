---
name: commit
description: >
  Generates a commit message from staged changes and creates the commit.
  Triggers: /commit, 커밋해줘, 커밋 메시지 만들어줘, commit this, commit message
---

# Smart Commit

Reads staged diff + recent log → generates a commit message matching the project's convention → commits.

## Procedure

### Step 1 — Read context

Run in parallel:
```bash
git diff --staged
git log --oneline -10
```

If nothing is staged, tell the user and stop.

### Step 2 — Detect project convention

Check project CLAUDE.md for:
- **Language**: Korean or English?
- **Format**: conventional commit (`feat:`, `fix:`) or issue-based (`[#123] 설명`)?
- **Issue number**: required?

If no project convention found, use conventional commit format in English.

### Step 3 — Generate message

**Conventional format (default):**
```
{type}({scope}): {description}

{body — only if non-obvious}
```

Types: `feat` `fix` `refactor` `test` `docs` `chore` `perf`

**Issue-based format (when project uses it):**
```
[#{issue}] {description}
```

Rules:
- Subject line ≤ 72 chars
- Imperative mood ("Add" not "Added")
- No period at end of subject
- Body only when the why isn't obvious from the diff

### Step 4 — Confirm and commit

Show the generated message and ask for confirmation:
```
커밋 메시지:
{message}

진행할까요? (y/n)
```

On confirm:
```bash
git commit -m "$(cat <<'EOF'
{message}
EOF
)"
```

### Step 5 — Report

Show the commit hash and one-line summary, then output:

```
## 사람이 확인해야 할 것
- [ ] 스테이징된 파일이 이 작업 범위에 맞는지 (`git show --stat HEAD`)
- [ ] 커밋 메시지가 이슈/PR 번호를 올바르게 참조하는지
- [ ] 민감한 정보(키, 패스워드, 토큰)가 포함되지 않았는지
```

## Notes

- Never use `--no-verify`
- If pre-commit hook fails, fix the issue — do not bypass
- Co-author line only when the user explicitly requests it
