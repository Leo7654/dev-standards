# Git 워크플로우

## 브랜치 패턴

```
feature/기능명
fix/버그명
refactor/영역명
docs/문서명
```

- `main` 직접 push 금지
- 커밋 전 사용자 승인 필수

## 커밋 메시지

```
타입: 간결한 제목 (50자 이내)

- 변경 사항 1
- 변경 사항 2
```

타입: `feat` / `fix` / `refactor` / `docs` / `test` / `chore`

## PR 생성

```bash
git push -u origin feature/기능명

gh pr create --title "feat: 제목" --body "$(cat <<'BODY'
## Summary
변경 내용

## Changes
- 항목 1

## Test Results
✅ 결과
BODY
)"
```

## 커밋 전 체크

```bash
# Python
ruff check . --fix && ruff format . && pytest

# TypeScript
npm run lint && npx tsc --noEmit
```
