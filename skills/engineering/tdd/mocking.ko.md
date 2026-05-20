# Mock을 사용할 때

Mock은 **시스템 경계**에서만 사용합니다.

- 외부 API(결제, 이메일 등)
- 데이터베이스(때때로 - 테스트 DB 선호)
- 시간/무작위성
- 파일 시스템(때때로)

Mock하지 말 것:

- 자신이 만든 클래스/모듈
- 내부 협력자
- 자신이 제어하는 모든 것

## Mock 가능성을 위한 설계

시스템 경계에서는 mock하기 쉬운 인터페이스를 설계합니다.

**1. 의존성 주입 사용**

외부 의존성을 내부에서 만들지 말고 인자로 받습니다.

```typescript
// Easy to mock
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// Hard to mock
function processPayment(order) {
  const client = new StripeClient(process.env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. generic fetcher보다 SDK 스타일 인터페이스 선호**

조건 로직이 있는 generic 함수 하나 대신, 외부 작업마다 구체적인 함수를 만듭니다.

```typescript
// GOOD: Each function is independently mockable
const api = {
  getUser: (id) => fetch(`/users/${id}`),
  getOrders: (userId) => fetch(`/users/${userId}/orders`),
  createOrder: (data) => fetch('/orders', { method: 'POST', body: data }),
};

// BAD: Mocking requires conditional logic inside the mock
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

SDK 접근의 의미:
- 각 mock은 하나의 특정 shape를 반환합니다.
- 테스트 설정에 조건 로직이 없습니다.
- 테스트가 어떤 endpoint를 실행하는지 보기 쉽습니다.
- endpoint별 타입 안전성이 있습니다.
