# CLAUDE.md — {프로젝트명}

{한 줄 프로젝트 설명} — 전체 설명은 [`README.md`](../README.md) 참고.

> 코딩 표준: [`.standards/`](.standards/) (git submodule)

---

## 빠른 명령어

```bash
# Python
pip install -r requirements.txt
pytest && ruff check . --fix && ruff format .

# TypeScript
npm install && npm run dev
npm run lint && npx playwright test
```

---

## 코딩 프로세스

```
1. 스펙: .spec/NNN-name.spec.md
2. 승인
3. 구현
4. 체크박스 [x] 업데이트
5. 커밋 + PR
```

→ [스펙 기반 개발](.standards/process/spec-driven-dev.md)
→ [Git 워크플로우](.standards/process/git-workflow.md)
→ [코딩 표준](.standards/coding-standards/)

---

## 프로젝트 특화 규칙

{여기에 이 프로젝트만의 규칙 작성}

---

## 구현 완료 체크리스트

- [ ] 스펙 체크박스 모두 [x]
- [ ] 테스트 통과
- [ ] `ruff check .` / `npm run lint` 오류 없음
- [ ] **PR 생성됨**

## 안티패턴

- ❌ 스펙 없이 구현
- ❌ 승인 없이 커밋/푸시
- ❌ 테스트 없이 코드 작성
