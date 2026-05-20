---
name: tdd
description: red-green-refactor 루프를 사용하는 테스트 주도 개발입니다. 사용자가 TDD로 기능을 만들거나 버그를 고치고 싶어 하거나, "red-green-refactor"를 언급하거나, 통합 테스트를 원하거나, test-first 개발을 요청할 때 사용합니다.
---

# 테스트 주도 개발

## 철학

**핵심 원칙**: 테스트는 구현 세부사항이 아니라 public interface를 통해 동작을 검증해야 합니다. 코드는 완전히 바뀔 수 있지만 테스트는 그래서는 안 됩니다.

**좋은 테스트**는 통합 스타일입니다. public API를 통해 실제 코드 경로를 실행합니다. 시스템이 _어떻게_ 동작하는지가 아니라 _무엇을_ 하는지 설명합니다. 좋은 테스트는 명세처럼 읽힙니다. "user can checkout with valid cart"는 어떤 능력이 존재하는지 정확히 말합니다. 이런 테스트는 내부 구조에 관심이 없기 때문에 리팩터링 후에도 살아남습니다.

**나쁜 테스트**는 구현에 결합되어 있습니다. 내부 협력자를 mock하거나, private method를 테스트하거나, 인터페이스를 쓰는 대신 데이터베이스를 직접 조회하는 식의 외부 수단으로 검증합니다. 경고 신호: 리팩터링했는데 동작은 변하지 않았는데도 테스트가 깨집니다. 내부 함수를 rename했는데 테스트가 실패한다면, 그 테스트는 동작이 아니라 구현을 테스트한 것입니다.

예시는 [tests.md](tests.md)를, mocking 지침은 [mocking.md](mocking.md)를 보십시오.

## 안티패턴: 수평 슬라이스

**모든 테스트를 먼저 쓰고, 그 다음 모든 구현을 쓰지 마십시오.** 이것은 "horizontal slicing"입니다. RED를 "모든 테스트 작성"으로, GREEN을 "모든 코드 작성"으로 취급합니다.

이 방식은 **형편없는 테스트**를 만듭니다.

- 한꺼번에 작성된 테스트는 _실제_ 동작이 아니라 _상상한_ 동작을 테스트합니다.
- 사용자에게 보이는 동작이 아니라 사물의 _형태_(데이터 구조, 함수 시그니처)를 테스트하게 됩니다.
- 테스트가 실제 변화에 둔감해집니다. 동작이 깨져도 통과하고, 동작이 괜찮아도 실패합니다.
- 헤드라이트보다 앞서 달립니다. 구현을 이해하기 전에 테스트 구조에 커밋합니다.

**올바른 접근**: tracer bullet을 통한 수직 슬라이스. 테스트 하나 → 구현 하나 → 반복. 각 테스트는 이전 사이클에서 배운 것에 반응합니다. 방금 코드를 작성했기 때문에 어떤 동작이 중요하고 어떻게 검증해야 하는지 정확히 압니다.

```
WRONG (horizontal):
  RED:   test1, test2, test3, test4, test5
  GREEN: impl1, impl2, impl3, impl4, impl5

RIGHT (vertical):
  RED→GREEN: test1→impl1
  RED→GREEN: test2→impl2
  RED→GREEN: test3→impl3
  ...
```

## 워크플로

### 1. 계획

코드베이스를 탐색할 때 프로젝트의 도메인 용어집을 사용해 테스트 이름과 인터페이스 어휘가 프로젝트 언어와 맞게 하고, 작업 영역의 ADR을 존중합니다.

코드를 쓰기 전에:

- [ ] 어떤 인터페이스 변경이 필요한지 사용자와 확인
- [ ] 어떤 동작을 테스트할지 사용자와 확인(우선순위 지정)
- [ ] [deep modules](deep-modules.md) 기회 식별(작은 인터페이스, 깊은 구현)
- [ ] [testability](interface-design.md)를 위한 인터페이스 설계
- [ ] 테스트할 동작 목록 작성(구현 단계가 아님)
- [ ] 계획에 대한 사용자 승인 받기

질문: "What should the public interface look like? Which behaviors are most important to test?"

**모든 것을 테스트할 수는 없습니다.** 어떤 동작이 가장 중요한지 사용자와 정확히 확인하십시오. 가능한 모든 edge case가 아니라 critical path와 복잡한 로직에 테스트 노력을 집중합니다.

### 2. Tracer Bullet

시스템에 대한 한 가지를 확인하는 테스트 하나를 작성합니다.

```
RED:   Write test for first behavior → test fails
GREEN: Write minimal code to pass → test passes
```

이것이 tracer bullet입니다. 경로가 end-to-end로 동작한다는 것을 증명합니다.

### 3. 점진적 루프

남은 각 동작에 대해:

```
RED:   Write next test → fails
GREEN: Minimal code to pass → passes
```

규칙:

- 한 번에 테스트 하나
- 현재 테스트를 통과할 만큼의 코드만
- 미래 테스트를 미리 예상하지 않기
- 관찰 가능한 동작에 테스트 집중

### 4. 리팩터링

모든 테스트가 통과하면 [refactor candidates](refactoring.md)를 찾습니다.

- [ ] 중복 추출
- [ ] 모듈 깊게 만들기(단순한 인터페이스 뒤로 복잡성 이동)
- [ ] 자연스러운 곳에 SOLID 원칙 적용
- [ ] 새 코드가 기존 코드에 대해 드러낸 문제 고려
- [ ] 각 리팩터링 단계 후 테스트 실행

**RED 상태에서는 절대 리팩터링하지 마십시오.** 먼저 GREEN에 도달하십시오.

## 사이클별 체크리스트

```
[ ] Test describes behavior, not implementation
[ ] Test uses public interface only
[ ] Test would survive internal refactor
[ ] Code is minimal for this test
[ ] No speculative features added
```
