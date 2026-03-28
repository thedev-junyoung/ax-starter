---
name: debug
description: >
  Analyzes an error or stack trace, finds the root cause, and suggests a fix.
  Triggers: /debug, 에러 분석해줘, 왜 에러나?, debug this, fix this error, 버그 찾아줘, 스택트레이스 분석
---

# Debug Assistant

Takes an error message or stack trace → locates the source → diagnoses root cause → proposes a minimal fix.

## Procedure

### Step 1 — Capture the error

If the user pasted an error, use that.
If not, ask: "에러 메시지나 스택 트레이스를 붙여넣어 주세요."

### Step 2 — Identify the failure point

From the stack trace, find:
- **File and line** where the error originates
- **Function/method** that threw it
- **Error type** (nil pointer, type mismatch, timeout, permission, etc.)

Read the identified file at the relevant line (±20 lines for context).

### Step 3 — Trace the call chain (if needed)

If the root cause isn't visible from the failure point alone:
- Read the caller one level up
- Check the data flowing into the failing function

Stop reading when the cause is clear. Do not read the entire codebase.

### Step 4 — Diagnose

State clearly:
1. **What** failed (exact error)
2. **Why** it failed (root cause — not just repeating the error)
3. **Where** the fix should go

### Step 5 — Propose fix

Show the minimal diff needed. Prefer fixing the root cause over adding a guard/fallback.

### Step 6 — Apply (optional)

Ask: "수정 적용할까요? (y/n)"

On confirm, apply the fix using Edit tool.

### Step 7 — Human review checklist

After applying:

```
## 변경 요약
- {file}:{line}: {what was changed}
- 원인: {root cause}
- 가정: {assumptions made}

## 사람이 확인해야 할 것
- [ ] 수정이 다른 호출 위치에 영향을 주지 않는지
- [ ] 동일한 패턴이 다른 파일에도 있지 않은지
- [ ] 테스트가 이 케이스를 커버하는지
```

## Behavior rules

- Diagnose before fixing — never patch symptoms without understanding cause
- Minimal change: fix only what's broken, don't refactor surrounding code
- If you need more context, ask specifically — don't guess

## Common patterns

| Error | Likely cause |
|---|---|
| nil pointer dereference | pointer not checked before use, missing initialization |
| index out of range | slice/array length not validated |
| context deadline exceeded | slow DB query, missing timeout, N+1 queries |
| undefined: X | missing import, wrong package, typo |
| cannot use X as type Y | wrong type passed, missing interface method |
| connection refused | service not running, wrong port/host in config |
