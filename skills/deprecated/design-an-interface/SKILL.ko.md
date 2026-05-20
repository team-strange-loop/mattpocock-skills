---
name: design-an-interface
description: 병렬 서브에이전트를 사용해 한 모듈에 대해 근본적으로 다른 여러 인터페이스 설계를 생성합니다. 사용자가 API를 설계하거나, 인터페이스 선택지를 탐색하거나, 모듈 형태를 비교하거나, "design it twice"를 언급할 때 사용합니다.
---

# 인터페이스 설계

"A Philosophy of Software Design"의 "Design It Twice"에 기반합니다. 첫 아이디어가 최고일 가능성은 낮습니다. 근본적으로 다른 여러 설계를 만들고 비교하십시오.

## 워크플로

### 1. 요구사항 수집

설계 전에 이해할 것:

- [ ] 이 모듈은 어떤 문제를 해결하는가?
- [ ] 호출자는 누구인가? (다른 모듈, 외부 사용자, 테스트)
- [ ] 핵심 작업은 무엇인가?
- [ ] 제약이 있는가? (성능, 호환성, 기존 패턴)
- [ ] 내부에 숨겨야 할 것과 노출해야 할 것은 무엇인가?

묻기: "What does this module need to do? Who will use it?"

### 2. 설계 생성(병렬 서브에이전트)

Task 도구를 사용해 3개 이상의 서브에이전트를 동시에 시작합니다. 각 에이전트는 **근본적으로 다른** 접근을 만들어야 합니다.

```
Prompt template for each sub-agent:

Design an interface for: [module description]

Requirements: [gathered requirements]

Constraints for this design: [assign a different constraint to each agent]
- Agent 1: "Minimize method count - aim for 1-3 methods max"
- Agent 2: "Maximize flexibility - support many use cases"
- Agent 3: "Optimize for the most common case"
- Agent 4: "Take inspiration from [specific paradigm/library]"

Output format:
1. Interface signature (types/methods)
2. Usage example (how caller uses it)
3. What this design hides internally
4. Trade-offs of this approach
```

### 3. 설계 제시

각 설계를 다음과 함께 보여 줍니다.

1. **Interface signature** - 타입, 메서드, 파라미터
2. **Usage examples** - 호출자가 실제로 어떻게 사용하는지
3. **What it hides** - 내부에 숨기는 복잡성

사용자가 비교 전에 각 접근을 소화할 수 있도록 설계를 순서대로 제시합니다.

### 4. 설계 비교

모든 설계를 보여 준 뒤 다음 기준으로 비교합니다.

- **인터페이스 단순성**: 더 적은 메서드, 더 단순한 파라미터
- **범용 vs 특화**: 유연성 vs 초점
- **구현 효율성**: 이 형태가 효율적인 내부 구현을 허용하는가?
- **깊이**: 큰 복잡성을 숨기는 작은 인터페이스(좋음) vs 얇은 구현을 가진 큰 인터페이스(나쁨)
- **올바르게 쓰기 쉬움** vs **잘못 쓰기 쉬움**

tradeoff는 표가 아니라 산문으로 논의합니다. 설계들이 가장 크게 갈리는 지점을 강조합니다.

### 5. 종합

최선의 설계는 여러 선택지의 통찰을 결합하는 경우가 많습니다. 묻습니다.

- "Which design best fits your primary use case?"
- "Any elements from other designs worth incorporating?"

## 평가 기준

"A Philosophy of Software Design"에서:

**인터페이스 단순성**: 더 적은 메서드, 더 단순한 파라미터 = 배우기 쉽고 올바르게 쓰기 쉽습니다.

**범용성**: 변경 없이 미래 사용 사례를 처리할 수 있습니다. 단 과도한 일반화는 조심하십시오.

**구현 효율성**: 인터페이스 형태가 효율적 구현을 허용하는가? 아니면 어색한 내부 구조를 강요하는가?

**깊이**: 상당한 복잡성을 숨기는 작은 인터페이스 = 깊은 모듈(좋음). 얇은 구현을 가진 큰 인터페이스 = 얕은 모듈(피함).

## 안티패턴

- 서브에이전트들이 비슷한 설계를 만들게 두지 마십시오. 근본적 차이를 강제하십시오.
- 비교를 건너뛰지 마십시오. 가치는 대비에 있습니다.
- 구현하지 마십시오. 이것은 순수하게 인터페이스 형태에 관한 것입니다.
- 구현 노력만 기준으로 평가하지 마십시오.
