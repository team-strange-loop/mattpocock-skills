# Interface Design

사용자가 선택한 deepening 후보에 대해 대안 interface를 탐색하고 싶어 할 때 이 병렬 서브에이전트 패턴을 사용합니다. "Design It Twice"(Ousterhout)에 기반합니다. 첫 아이디어가 최고일 가능성은 낮습니다.

[LANGUAGE.md](LANGUAGE.md)의 어휘인 **module**, **interface**, **seam**, **adapter**, **leverage**를 사용합니다.

## 프로세스

### 1. 문제 공간 framing

서브에이전트를 시작하기 전에 선택한 후보의 문제 공간을 사용자에게 설명합니다.

- 새 interface가 만족해야 하는 constraints
- 의존하는 dependency와 그것이 속한 범주([DEEPENING.md](DEEPENING.md) 참조)
- constraints를 구체화하기 위한 거친 illustrative code sketch. 제안이 아니라 constraints를 구체적으로 보여 주는 도구입니다.

이를 사용자에게 보여 준 뒤 즉시 2단계로 진행합니다. 사용자가 읽고 생각하는 동안 서브에이전트들이 병렬로 작업합니다.

### 2. 서브에이전트 시작

Agent 도구를 사용해 3개 이상의 서브에이전트를 병렬로 시작합니다. 각 에이전트는 deepened module에 대해 **근본적으로 다른** interface를 만들어야 합니다.

각 서브에이전트에는 별도의 기술 brief를 줍니다(파일 경로, coupling 세부사항, [DEEPENING.md](DEEPENING.md)의 dependency category, seam 뒤에 있는 것). 이 brief는 1단계의 사용자용 문제 공간 설명과 독립적입니다. 각 agent에는 서로 다른 설계 constraint를 줍니다.

- Agent 1: "Minimize the interface — aim for 1–3 entry points max. Maximise leverage per entry point."
- Agent 2: "Maximise flexibility — support many use cases and extension."
- Agent 3: "Optimise for the most common caller — make the default case trivial."
- Agent 4 (if applicable): "Design around ports & adapters for cross-seam dependencies."

각 서브에이전트가 architecture language와 프로젝트의 domain language로 일관되게 이름 붙일 수 있도록 brief에 [LANGUAGE.md](LANGUAGE.md) 어휘와 CONTEXT.md 어휘를 모두 포함합니다.

각 서브에이전트 출력:

1. Interface(타입, 메서드, 파라미터, invariant, ordering, error mode)
2. 호출자가 어떻게 사용하는지 보여 주는 usage example
3. implementation이 seam 뒤에 숨기는 것
4. dependency strategy와 adapter([DEEPENING.md](DEEPENING.md) 참조)
5. tradeoff — leverage가 높은 곳, 얇은 곳

### 3. 제시 및 비교

사용자가 각 설계를 흡수할 수 있도록 순서대로 제시한 뒤 산문으로 비교합니다. **depth**(interface에서의 leverage), **locality**(변화가 집중되는 위치), **seam placement**를 기준으로 대비합니다.

비교 후 자신의 추천을 제시합니다. 어떤 설계가 가장 강하다고 생각하는지와 이유를 말합니다. 여러 설계의 요소가 잘 결합될 수 있다면 hybrid를 제안합니다. 의견 있게 하십시오. 사용자는 메뉴가 아니라 강한 판단을 원합니다.
