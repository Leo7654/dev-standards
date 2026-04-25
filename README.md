# dev-standards

공유 코딩 표준, 개발 프로세스, 템플릿 모음.
여러 프로젝트에서 **git submodule**로 링크하여 사용합니다.

## 사용 방법 (submodule)

```bash
# 프로젝트에 submodule 추가
git submodule add https://github.com/YOUR_USERNAME/dev-standards .standards

# 초기화 (클론 후)
git submodule update --init --recursive

# 업데이트
git submodule update --remote .standards
```

## 구조

```
dev-standards/
├── coding-standards/
│   ├── python.md          # ruff, black, mypy
│   ├── typescript.md      # ESLint, Prettier
│   └── line-count.md      # 파일·문서 라인수 한도
├── process/
│   ├── spec-driven-dev.md # 스펙 기반 개발
│   ├── git-workflow.md    # Git 브랜치·커밋·PR
│   └── testing.md         # 테스트 작성 표준
└── templates/
    ├── spec/
    │   ├── feature.spec.md
    │   ├── bugfix.spec.md
    │   └── refactor.spec.md
    └── CLAUDE.md          # 새 프로젝트용 CLAUDE.md 템플릿
```

## 프로젝트 CLAUDE.md 연동 예시

```markdown
→ [코딩 표준](.standards/coding-standards/python.md)
→ [개발 프로세스](.standards/process/spec-driven-dev.md)
→ [Git 워크플로우](.standards/process/git-workflow.md)
```
