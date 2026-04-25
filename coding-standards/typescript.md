# TypeScript / JavaScript 코딩 표준

## 도구

| 도구 | 역할 | 명령어 |
|------|------|--------|
| **ESLint** | 린트 | `npm run lint` |
| **Prettier** | 포맷 | `npx prettier --write .` |
| **TypeScript** | 타입 체크 | `npx tsc --noEmit` |
| **Vitest** | 유닛 테스트 | `npx vitest` |
| **Playwright** | E2E 테스트 | `npx playwright test` |

## .eslintrc 기본 설정

```js
module.exports = {
  extends: ['next/core-web-vitals', 'plugin:@typescript-eslint/recommended'],
  rules: {
    '@typescript-eslint/no-explicit-any': 'warn',
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    'no-console': ['warn', { allow: ['warn', 'error'] }],
  },
}
```

## 규칙 요약

- `any` 최소화 — 구체적 타입 사용
- `interface` 선호 (객체 형태)
- `async/await` 선호
- 컴포넌트: 함수형 + 화살표 함수

```typescript
// ✅
interface StockInfo { ticker: string; name: string; price: number }
const fetchStock = async (ticker: string): Promise<StockInfo> => { ... }

// ❌
const fetchStock = (ticker: any) => fetch(...).then(r => r.json())
```

## 커밋 전 체크

```bash
npm run lint && npx tsc --noEmit && npx vitest run
```
