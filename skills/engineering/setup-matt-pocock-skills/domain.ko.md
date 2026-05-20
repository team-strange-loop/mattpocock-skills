# Domain Docs

엔지니어링 스킬이 코드베이스를 탐색할 때 이 저장소의 도메인 문서를 어떻게 소비해야 하는지 설명합니다.

## 탐색 전에 읽을 것

- 저장소 루트의 **`CONTEXT.md`**, 또는
- 존재한다면 저장소 루트의 **`CONTEXT-MAP.md`** — 컨텍스트별 `CONTEXT.md`를 가리킵니다. 주제와 관련 있는 것을 각각 읽습니다.
- **`docs/adr/`** — 작업하려는 영역에 영향을 주는 ADR을 읽습니다. multi-context 저장소에서는 컨텍스트 범위 결정을 위해 `src/<context>/docs/adr/`도 확인합니다.

이 파일들이 없으면 **조용히 진행**하십시오. 부재를 지적하지 말고, upfront로 만들자고 제안하지 마십시오. producer 스킬(`/grill-with-docs`)이 용어나 결정이 실제로 해결될 때 lazy하게 만듭니다.

## 파일 구조

Single-context 저장소(대부분의 저장소):

```
/
├── CONTEXT.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

Multi-context 저장소(루트에 `CONTEXT-MAP.md` 존재):

```
/
├── CONTEXT-MAP.md
├── docs/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── CONTEXT.md
    │   └── docs/adr/                  ← context-specific decisions
    └── billing/
        ├── CONTEXT.md
        └── docs/adr/
```

## 용어집의 어휘 사용

출력에서 도메인 개념을 이름 붙일 때(이슈 제목, 리팩터링 제안, 가설, 테스트 이름 등) `CONTEXT.md`에 정의된 용어를 사용하십시오. 용어집이 명시적으로 피하라고 한 동의어로 표류하지 마십시오.

필요한 개념이 아직 용어집에 없다면 신호입니다. 프로젝트가 쓰지 않는 언어를 발명하고 있거나(재고), 실제 공백이 있는 것입니다(`/grill-with-docs`를 위해 기록).

## ADR 충돌 표시

출력이 기존 ADR과 모순된다면 조용히 덮어쓰지 말고 명시적으로 드러내십시오.

> _Contradicts ADR-0007 (event-sourced orders) — but worth reopening because…_
