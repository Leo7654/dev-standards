# Python 코딩 표준

## 도구

| 도구 | 역할 | 명령어 |
|------|------|--------|
| **ruff** | 린트 + 자동 포맷 | `ruff check . --fix && ruff format .` |
| **black** | 포맷터 | `black .` |
| **mypy** | 정적 타입 체크 | `mypy .` |
| **pytest** | 테스트 | `pytest` |

## 설치

```bash
pip install ruff black mypy pytest pytest-asyncio pytest-cov
```

## pyproject.toml 기본 설정

```toml
[tool.ruff]
line-length = 100
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]

[tool.ruff.format]
quote-style = "double"

[tool.black]
line-length = 100
target-version = ["py310", "py311"]

[tool.mypy]
python_version = "3.10"
ignore_missing_imports = true
```

## 규칙 요약

- 줄 길이: **100자** 이하
- 따옴표: **double quotes**
- 타입 힌트: 함수 시그니처 필수
- 에러 처리: 명시적 예외 + 로깅 + Fail-Fast
- 외부 API 호출: 재시도 로직 포함

```python
# ✅
def run_backtest(df: pd.DataFrame, params: Params) -> tuple[dict, pd.DataFrame]:
    ...

# ❌
def run(df, p):
    ...
```

## 커밋 전 체크

```bash
ruff check . --fix && ruff format . && black --check . && mypy . && pytest
```
