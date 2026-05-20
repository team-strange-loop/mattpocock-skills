# Language

이 스킬이 만드는 모든 제안의 공유 어휘입니다. 이 용어를 정확히 사용하십시오. "component", "service", "API", "boundary"로 바꾸지 마십시오. 일관된 언어가 전부입니다.

## 용어

**Module**
interface와 implementation을 가진 모든 것. 의도적으로 규모에 무관합니다. function, class, package, tier-spanning slice 모두에 똑같이 적용됩니다.
_피할 표현_: unit, component, service.

**Interface**
호출자가 module을 올바르게 사용하기 위해 알아야 하는 모든 것. 타입 시그니처뿐 아니라 invariant, ordering constraint, error mode, required configuration, performance characteristic도 포함합니다.
_피할 표현_: API, signature(너무 좁음. type-level surface만 가리킴).

**Implementation**
module 안에 있는 것, 즉 코드 본문입니다. **Adapter**와 구분됩니다. 어떤 것은 큰 implementation을 가진 작은 adapter(Postgres repo)일 수도 있고, 작은 implementation을 가진 큰 adapter(in-memory fake)일 수도 있습니다. seam이 주제라면 "adapter"를 쓰고, 아니면 "implementation"을 씁니다.

**Depth**
interface에서의 leverage입니다. 호출자(또는 테스트)가 배워야 하는 interface 단위당 실행할 수 있는 behaviour의 양입니다. 많은 behaviour가 작은 interface 뒤에 있으면 module은 **deep**합니다. interface가 implementation만큼 복잡하면 module은 **shallow**합니다.

**Seam** _(Michael Feathers에서)_
그 위치를 직접 편집하지 않고 behaviour를 바꿀 수 있는 곳입니다. module의 interface가 존재하는 *위치*입니다. seam을 어디에 둘지는 그 뒤에 무엇을 둘지와는 별개의 설계 결정입니다.
_피할 표현_: boundary(DDD의 bounded context와 의미가 과부하됨).

**Adapter**
seam에서 interface를 만족하는 구체적인 것. substance(내부에 무엇이 있는지)가 아니라 *role*(어떤 slot을 채우는지)을 설명합니다.

**Leverage**
호출자가 depth에서 얻는 것. 배워야 하는 interface 단위당 더 많은 capability. 하나의 implementation이 N개의 call site와 M개의 test에 보답합니다.

**Locality**
maintainer가 depth에서 얻는 것. 변화, 버그, 지식, 검증이 호출자 전체에 퍼지지 않고 한 곳에 집중됩니다. 한 번 고치면 모든 곳에서 고쳐집니다.

## 원칙

- **Depth는 implementation이 아니라 interface의 속성입니다.** deep module은 내부적으로 작고 mock 가능하며 교체 가능한 부분들로 구성될 수 있습니다. 단지 그것들이 interface의 일부가 아닐 뿐입니다. module은 interface의 **external seam**뿐 아니라 implementation 내부의 **internal seams**(private, 자체 테스트에서 사용)를 가질 수 있습니다.
- **Deletion test.** module을 삭제한다고 상상하십시오. 복잡성이 사라진다면 그 module은 아무것도 숨기고 있지 않았습니다(pass-through). 복잡성이 N개의 호출자에 다시 나타난다면 그 module은 제 몫을 하고 있었습니다.
- **The interface is the test surface.** 호출자와 테스트는 같은 seam을 건넙니다. interface 너머를 테스트하고 싶다면 module shape가 잘못되었을 가능성이 높습니다.
- **One adapter means a hypothetical seam. Two adapters means a real one.** 실제로 그 seam을 가로질러 달라지는 것이 없으면 seam을 도입하지 마십시오.

## 관계

- **Module**은 정확히 하나의 **Interface**를 가집니다(호출자와 테스트에 제시하는 surface).
- **Depth**는 **Module**의 속성이며 **Interface**를 기준으로 측정됩니다.
- **Seam**은 **Module**의 **Interface**가 존재하는 위치입니다.
- **Adapter**는 **Seam**에 위치하고 **Interface**를 만족합니다.
- **Depth**는 호출자에게 **Leverage**를, maintainer에게 **Locality**를 만듭니다.

## 거부된 framing

- **implementation line과 interface line의 비율로서의 Depth**(Ousterhout): implementation을 부풀리는 것을 보상합니다. 우리는 depth-as-leverage를 사용합니다.
- **"Interface"를 TypeScript `interface` 키워드나 class public method로 보는 것**: 너무 좁습니다. 여기서 interface는 호출자가 알아야 하는 모든 사실을 포함합니다.
- **"Boundary"**: DDD의 bounded context와 의미가 과부하됩니다. **seam** 또는 **interface**라고 말하십시오.
