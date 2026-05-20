# Deepening

의존성이 있는 shallow module 묶음을 안전하게 deepen하는 방법입니다. [LANGUAGE.md](LANGUAGE.md)의 어휘인 **module**, **interface**, **seam**, **adapter**를 전제로 합니다.

## 의존성 범주

deepening 후보를 평가할 때 의존성을 분류합니다. 범주는 deepened module이 seam을 가로질러 어떻게 테스트되는지를 결정합니다.

### 1. In-process

순수 계산, in-memory 상태, I/O 없음. 항상 deepen할 수 있습니다. module들을 병합하고 새 interface를 통해 직접 테스트합니다. adapter가 필요 없습니다.

### 2. Local-substitutable

로컬 테스트 대역이 있는 의존성(PGLite for Postgres, in-memory filesystem). 대역이 존재하면 deepen할 수 있습니다. deepened module은 테스트 스위트에서 대역을 실행해 테스트합니다. seam은 내부에 있으며 module의 외부 interface에는 port가 없습니다.

### 3. Remote but owned (Ports & Adapters)

네트워크 경계 너머의 자체 서비스(microservices, internal APIs). seam에 **port**(interface)를 정의합니다. deep module이 logic을 소유하고 transport는 **adapter**로 주입됩니다. 테스트는 in-memory adapter를 사용합니다. 프로덕션은 HTTP/gRPC/queue adapter를 사용합니다.

권장 형태: *"Define a port at the seam, implement an HTTP adapter for production and an in-memory adapter for testing, so the logic sits in one deep module even though it's deployed across a network."*

### 4. True external (Mock)

Stripe, Twilio 등 통제할 수 없는 third-party service. deepened module은 외부 의존성을 injected port로 받고, 테스트는 mock adapter를 제공합니다.

## Seam 규율

- **One adapter means a hypothetical seam. Two adapters means a real one.** 최소 두 adapter(보통 production + test)가 정당화되지 않으면 port를 도입하지 마십시오. single-adapter seam은 단지 간접화입니다.
- **Internal seams vs external seams.** deep module은 interface의 external seam뿐 아니라 implementation 내부의 internal seam(자체 테스트에서 사용, private)을 가질 수 있습니다. 테스트가 쓴다는 이유만으로 internal seam을 interface로 노출하지 마십시오.

## 테스트 전략: 겹치지 말고 대체

- deepened module interface의 테스트가 생기면 shallow module에 있던 오래된 unit test는 낭비가 됩니다. 삭제하십시오.
- deepened module의 interface에서 새 테스트를 작성합니다. **interface is the test surface**.
- 테스트는 interface를 통해 관찰 가능한 결과를 assertion해야 하며, 내부 상태를 assertion하지 않습니다.
- 테스트는 내부 리팩터링 후에도 살아남아야 합니다. behaviour를 설명해야지 implementation을 설명하면 안 됩니다. implementation이 바뀔 때 테스트도 바뀌어야 한다면, interface를 넘어 테스트하고 있는 것입니다.
