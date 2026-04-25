# 테스트 작성 표준

## 원칙

- 모든 새 기능에 테스트 필수 (스펙 체크박스마다 최소 1개)
- 테스트명은 스펙 기능을 설명해야 함

## Python 구조

```
tests/
├── unit/        # 단일 함수/클래스
├── integration/ # 외부 서비스 연동
└── backtest/    # (도메인별 추가)
```

```python
# 파일: test_{module}.py
class TestGetStockFinancials:
    """[Spec NNN] 재무지표 조회"""

    def test_returns_data_for_known_ticker(self): ...
    def test_returns_none_for_unknown_ticker(self): ...
    def test_fallback_when_no_api_key(self): ...
```

## Playwright E2E

```typescript
// webapp/e2e/{page}.spec.ts
test.describe('{Page} — [Spec NNN]', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/{route}')
    await page.waitForLoadState('networkidle')
  })

  test('핵심 UI가 표시됨', async ({ page }) => {
    await expect(page.locator('h1')).toBeVisible()
  })
})
```

## API 키 조건부 테스트

```python
import os, pytest

HAS_KEY = bool(os.getenv("SOME_API_KEY"))

@pytest.mark.skipif(not HAS_KEY, reason="API key not set")
class TestLiveIntegration: ...
```
