---
name: improve-codebase-architecture
description: CONTEXT.md의 도메인 언어와 docs/adr/의 결정을 바탕으로 코드베이스에서 deepening 기회를 찾습니다. 사용자가 아키텍처를 개선하거나, 리팩터링 기회를 찾거나, 강하게 결합된 모듈을 통합하거나, 코드베이스를 더 테스트 가능하고 AI가 탐색하기 쉽게 만들고 싶어 할 때 사용합니다.
---

# 코드베이스 아키텍처 개선

아키텍처 마찰을 드러내고 **deepening opportunities**를 제안합니다. shallow module을 deep module로 바꾸는 리팩터링입니다. 목표는 testability와 AI-navigability입니다.

## 용어집

모든 제안에서 이 용어를 정확히 사용하십시오. 일관된 언어가 핵심입니다. "component", "service", "API", "boundary"로 표류하지 마십시오. 전체 정의는 [LANGUAGE.md](LANGUAGE.md)에 있습니다.

- **Module** — interface와 implementation을 가진 모든 것(function, class, package, slice).
- **Interface** — 호출자가 module을 사용하기 위해 알아야 하는 모든 것: 타입, invariant, error mode, 순서, config. 타입 시그니처만이 아닙니다.
- **Implementation** — 내부 코드.
- **Depth** — interface에서의 leverage: 작은 interface 뒤의 많은 behaviour. **Deep** = 높은 leverage. **Shallow** = interface가 implementation만큼 복잡함.
- **Seam** — interface가 존재하는 위치. 제자리 편집 없이 behaviour를 바꿀 수 있는 곳. ("boundary" 대신 이것을 사용)
- **Adapter** — seam에서 interface를 만족하는 구체적인 것.
- **Leverage** — depth가 호출자에게 주는 것.
- **Locality** — depth가 maintainer에게 주는 것: 변화, 버그, 지식이 한 곳에 집중됨.

핵심 원칙([LANGUAGE.md](LANGUAGE.md)에 전체 목록):

- **Deletion test**: module을 삭제한다고 상상하십시오. 복잡성이 사라지면 pass-through였습니다. 복잡성이 N개의 호출자에 다시 나타나면 제 몫을 하고 있었습니다.
- **The interface is the test surface.**
- **One adapter = hypothetical seam. Two adapters = real seam.**

이 스킬은 프로젝트의 도메인 모델에서 _정보를 얻습니다_. 도메인 언어는 좋은 seam에 이름을 붙여 주고, ADR은 스킬이 다시 논쟁하지 말아야 할 결정을 기록합니다.

## 프로세스

### 1. 탐색

먼저 프로젝트의 도메인 용어집과 작업 영역의 관련 ADR을 읽습니다.

그 다음 Agent 도구를 `subagent_type=Explore`로 사용해 코드베이스를 걸어 다닙니다. 딱딱한 heuristic을 따르지 마십시오. 유기적으로 탐색하고, 어디서 마찰을 느끼는지 기록하십시오.

- 한 개념을 이해하기 위해 많은 작은 module 사이를 오가야 하는 곳은 어디인가?
- 어떤 module이 **shallow**인가? interface가 implementation만큼 복잡한 곳은 어디인가?
- testability만을 위해 pure function이 추출됐지만, 실제 버그는 그것들이 호출되는 방식에 숨어 있는 곳은 어디인가(**locality** 없음)?
- 강하게 결합된 module들이 seam 너머로 새는 곳은 어디인가?
- 코드베이스의 어떤 부분이 테스트되지 않았거나 현재 interface로 테스트하기 어려운가?

shallow로 의심되는 것에는 **deletion test**를 적용하십시오. 삭제하면 복잡성이 집중되는가, 아니면 그냥 이동하는가? "예, 집중된다"가 원하는 신호입니다.

### 2. 후보를 HTML 보고서로 제시

저장소에 아무것도 남기지 않도록 OS 임시 디렉터리에 self-contained HTML 파일을 작성합니다. temp dir은 `$TMPDIR`에서 확인하고, 없으면 `/tmp`(Windows는 `%TEMP%`)로 fallback합니다. 각 실행이 새 파일을 갖도록 `<tmpdir>/architecture-review-<timestamp>.html`에 씁니다. 사용자에게 열어 줍니다. Linux는 `xdg-open <path>`, macOS는 `open <path>`, Windows는 `start <path>`를 사용하고 절대 경로를 알려 줍니다.

보고서는 레이아웃과 스타일링에 **Tailwind via CDN**을 사용하고, graph/flow/sequence가 구조를 잘 전달할 때 diagram에는 **Mermaid via CDN**을 사용합니다. Mermaid와 hand-crafted CSS/SVG visual을 섞으십시오. 관계가 graph-shaped(call graph, dependency, sequence)일 때 Mermaid를 사용하고, 더 editorial한 것(mass diagram, cross-section, collapse animation)이 필요하면 직접 만든 div/SVG를 사용합니다. 각 후보에는 **before/after visualisation**이 필요합니다. 시각적으로 만드십시오.

각 후보는 같은 템플릿을 카드로 렌더링합니다.

- **Files** — 관련 파일/module
- **Problem** — 현재 아키텍처가 왜 마찰을 일으키는지
- **Solution** — 무엇이 바뀌는지 plain English로 설명
- **Benefits** — locality와 leverage 관점, 테스트가 어떻게 개선되는지
- **Before / After diagram** — shallow함과 deepening을 보여 주는 side-by-side custom drawing
- **Recommendation strength** — `Strong`, `Worth exploring`, `Speculative` 중 하나, badge로 렌더링

보고서 마지막에는 **Top recommendation** 섹션을 둡니다. 어떤 후보를 먼저 다룰지와 그 이유를 적습니다.

**도메인에는 CONTEXT.md 어휘를, 아키텍처에는 [LANGUAGE.md](LANGUAGE.md) 어휘를 사용하십시오.** `CONTEXT.md`가 "Order"를 정의한다면 "the Order intake module"이라고 말하십시오. "the FooBarHandler"나 "the Order service"라고 말하지 마십시오.

**ADR conflicts**: 후보가 기존 ADR과 모순된다면, 그 ADR을 다시 열 만한 실제 마찰이 있을 때만 드러내십시오. 카드 안에 명확히 표시합니다(예: warning callout: _"contradicts ADR-0007 — but worth reopening because…"_). ADR이 금지하는 모든 이론적 리팩터링을 나열하지 마십시오.

전체 HTML scaffold, diagram pattern, styling guidance는 [HTML-REPORT.md](HTML-REPORT.md)를 보십시오.

아직 interface를 제안하지 마십시오. 파일을 작성한 뒤 사용자에게 묻습니다: "Which of these would you like to explore?"

### 3. 질문 루프

사용자가 후보를 고르면 grilling 대화로 들어갑니다. 설계 트리를 함께 걷습니다. constraints, dependencies, deepened module의 shape, seam 뒤에 무엇이 있는지, 어떤 테스트가 살아남는지.

결정이 구체화되면 side effect가 inline으로 발생합니다.

- **`CONTEXT.md`에 없는 개념으로 deepened module 이름을 붙이는가?** `/grill-with-docs`와 같은 규율로 그 용어를 `CONTEXT.md`에 추가합니다([CONTEXT-FORMAT.md](../grill-with-docs/CONTEXT-FORMAT.md) 참조). 파일이 없으면 lazy하게 만듭니다.
- **대화 중 흐릿한 용어를 날카롭게 만들었는가?** 그 자리에서 `CONTEXT.md`를 갱신합니다.
- **사용자가 load-bearing reason으로 후보를 거절하는가?** ADR을 제안합니다. 표현: _"Want me to record this as an ADR so future architecture reviews don't re-suggest it?"_ 미래 탐색자가 같은 것을 다시 제안하지 않도록 실제로 필요한 이유일 때만 제안합니다. "지금은 가치 없음" 같은 일시적 이유나 자명한 이유는 건너뜁니다. [ADR-FORMAT.md](../grill-with-docs/ADR-FORMAT.md)를 보십시오.
- **deepened module의 대안 interface를 탐색하고 싶은가?** [INTERFACE-DESIGN.md](INTERFACE-DESIGN.md)를 보십시오.
