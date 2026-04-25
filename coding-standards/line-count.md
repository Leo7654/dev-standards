# 파일·문서 라인수 가이드 (토큰 절약)

LLM 컨텍스트 비용을 줄이기 위해 파일 크기를 제한합니다.

## 한도

| 유형 | 권장 | 최대 |
|------|------|------|
| Python 모듈 | ≤ 200줄 | 400줄 |
| TypeScript 컴포넌트 | ≤ 150줄 | 300줄 |
| TypeScript API 라우트 | ≤ 200줄 | 400줄 |
| 테스트 파일 | ≤ 200줄 | 400줄 |
| 스펙 문서 (`.spec.md`) | ≤ 150줄 | 300줄 |
| README.md | ≤ 50줄 | 100줄 |
| CLAUDE.md | ≤ 80줄 | 150줄 |

## 초과 시 분리

```
# ❌ 400줄 단일 파일
agent.py

# ✅ 책임별 분리
agent_core.py      # 핵심 로직
agent_tools.py     # 툴 정의
agent_stream.py    # 스트리밍
```

## 문서 요약 패턴

긴 문서는 **요약본 + 상세본** 분리:

```
process/
├── spec-driven-dev.md       # 요약 (≤50줄)
└── spec-driven-dev-full.md  # 상세 참고용
```
