# ax-starter

Claude Code 기반 개발 워크플로우 보일러플레이트.

에이전트가 프로젝트 맥락을 이해하고, 품질 높은 이슈를 만들고, 방어적으로 작업하도록 구조화된 시작점입니다.

## 구조

```
ax-starter/
├── CLAUDE.md              # 에이전트 베이스라인 (모든 Claude Code 세션에 자동 로드)
├── context/               # 서비스 맥락 파일 (에이전트가 필요할 때 로드)
│   ├── service.md         # 서비스 배경, 핵심 기능, 비즈니스 목표
│   ├── domains.md         # 도메인 개념, 용어집, 비즈니스 규칙
│   └── personas.md        # 팀 역할, 사용자 페르소나
└── skills/                # Claude Code 스킬 (슬래시 커맨드)
    ├── commit/            # /commit — staged diff → 커밋 메시지
    ├── pr-draft/          # /pr-draft — 브랜치 diff → PR 초안
    ├── debug/             # /debug — 에러 → 원인 분석 + 수정
    └── issue-draft/       # /issue-draft — PRD/회의록 → GitHub 이슈
```

## 빠른 시작

### 1. 포크 또는 클론

```bash
git clone https://github.com/thedev-junyoung/ax-starter.git my-project-ax
cd my-project-ax
```

### 2. 프로젝트에 맞게 채우기

`CLAUDE.md`의 `[FILL]` 섹션을 채웁니다:
- 프로젝트 이름, 스택, 주요 커맨드

`context/` 파일들을 채웁니다:
- `service.md`: 서비스 소개, 핵심 기능, 비즈니스 목표
- `domains.md`: 도메인 개념, 용어집
- `personas.md`: 팀 역할, 사용자 페르소나

### 3. Claude Code에서 심링크 연결

Claude Code는 `.claude/skills/`에서 스킬을 읽습니다:

```bash
mkdir -p .claude
ln -s ../skills .claude/skills
```

### 4. 스킬 사용

| 커맨드 | 설명 |
|---|---|
| `/commit` | 스테이징된 변경사항으로 커밋 메시지 생성 |
| `/pr-draft` | 현재 브랜치로 PR 초안 생성 |
| `/debug` | 에러 메시지 분석 및 수정 제안 |
| `/issue-draft` | PRD/회의록으로 GitHub 이슈 생성 |

## 핵심 원칙

### 방어적 AI 프로그래밍

모든 스킬은 작업 후 반드시 출력합니다:

```
## 변경 요약
- {파일}: {무엇을 왜 변경했는지}

## 사람이 확인해야 할 것
- [ ] {구체적으로 검토해야 할 것}
- [ ] {틀릴 수 있는 가정}
```

에이전트가 한 일을 사람이 맹목적으로 신뢰하지 않도록 합니다.

### 컨텍스트는 필요할 때만 로드

`context/` 파일들은 CLAUDE.md에 자동 포함되지 않습니다.
에이전트가 비즈니스 맥락이 필요할 때만 명시적으로 로드합니다.
→ 토큰 낭비 없이 필요한 순간에만 서비스 배경을 활용합니다.

## 조직 전체 활용

```
ax-starter (thedev-junyoung)   ← 범용 보일러플레이트
      ↓ fork
my-company-ax (org)            ← 회사/팀 특화 버전
      ↓ 각 프로젝트에서 참고
project-a, project-b, ...      ← CLAUDE.md + context/ 만 채우면 바로 사용
```

## 기여

이슈와 PR은 환영합니다.
