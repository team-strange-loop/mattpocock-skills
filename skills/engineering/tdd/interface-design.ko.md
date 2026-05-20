# 테스트 가능성을 위한 인터페이스 설계

좋은 인터페이스는 테스트를 자연스럽게 만듭니다.

1. **의존성을 만들지 말고 받기**

   ```typescript
   // Testable
   function processOrder(order, paymentGateway) {}

   // Hard to test
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```

2. **부수효과를 만들지 말고 결과 반환**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **작은 표면적**
   - 메서드가 적을수록 필요한 테스트가 적습니다.
   - 파라미터가 적을수록 테스트 설정이 단순합니다.
