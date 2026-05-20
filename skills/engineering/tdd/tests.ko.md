# 좋은 테스트와 나쁜 테스트

## 좋은 테스트

**통합 스타일**: 내부 부분의 mock이 아니라 실제 인터페이스를 통해 테스트합니다.

```typescript
// GOOD: Tests observable behavior
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

특징:

- 사용자/호출자가 신경 쓰는 동작을 테스트
- public API만 사용
- 내부 리팩터링 후에도 살아남음
- HOW가 아니라 WHAT을 설명
- 테스트당 하나의 논리적 assertion

## 나쁜 테스트

**구현 세부사항 테스트**: 내부 구조에 결합되어 있습니다.

```typescript
// BAD: Tests implementation details
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

위험 신호:

- 내부 협력자를 mocking
- private method 테스트
- 호출 횟수/순서 assertion
- 동작 변화 없이 리팩터링했는데 테스트가 깨짐
- 테스트 이름이 WHAT이 아니라 HOW를 설명
- 인터페이스 대신 외부 수단으로 검증

```typescript
// BAD: Bypasses interface to verify
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD: Verifies through interface
test("createUser makes user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  const retrieved = await getUser(user.id);
  expect(retrieved.name).toBe("Alice");
});
```
