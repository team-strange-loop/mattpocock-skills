---
name: migrate-to-shoehorn
description: 테스트 파일을 `as` 타입 단언에서 @total-typescript/shoehorn으로 마이그레이션합니다. 사용자가 shoehorn을 언급하거나, 테스트의 `as`를 대체하고 싶어 하거나, 부분 테스트 데이터가 필요할 때 사용합니다.
---

# Shoehorn으로 마이그레이션

## 왜 shoehorn인가?

`shoehorn`은 테스트에서 부분 데이터를 넘기면서도 TypeScript가 만족하도록 해 줍니다. `as` 단언을 타입 안전한 대안으로 대체합니다.

**테스트 코드에서만 사용합니다.** 프로덕션 코드에서는 절대 shoehorn을 쓰지 마십시오.

테스트에서 `as`가 가지는 문제:

- 사용하지 않는 쪽으로 훈련되어 있음
- 대상 타입을 직접 지정해야 함
- 의도적으로 잘못된 데이터를 만들 때 double-as(`as unknown as Type`)가 필요함

## 설치

```bash
npm i @total-typescript/shoehorn
```

## 마이그레이션 패턴

### 필요한 속성이 적은 큰 객체

Before:

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only care about body.id but must fake entire Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → `fromPartial()`

Before:

```ts
getUser({ body: { id: "123" } } as Request);
```

After:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → `fromAny()`

Before:

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

After:

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## 어떤 함수를 언제 쓰는가

| Function        | Use case                                           |
| --------------- | -------------------------------------------------- |
| `fromPartial()` | 타입 체크를 통과하는 부분 데이터를 넘길 때         |
| `fromAny()`     | 의도적으로 잘못된 데이터를 넘길 때(자동완성 유지)  |
| `fromExact()`   | 전체 객체를 강제할 때(나중에 fromPartial로 교체)   |

## 워크플로

1. **요구사항 수집** - 사용자에게 묻습니다.
   - 어떤 테스트 파일의 `as` 단언이 문제를 일으키는가?
   - 일부 속성만 중요한 큰 객체를 다루고 있는가?
   - 오류 테스트를 위해 의도적으로 잘못된 데이터를 넘겨야 하는가?

2. **설치 및 마이그레이션**:
   - [ ] 설치: `npm i @total-typescript/shoehorn`
   - [ ] `as` 단언이 있는 테스트 파일 찾기: `grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] `as Type`을 `fromPartial()`로 대체
   - [ ] `as unknown as Type`을 `fromAny()`로 대체
   - [ ] `@total-typescript/shoehorn`에서 import 추가
   - [ ] 타입 체크를 실행해 검증
