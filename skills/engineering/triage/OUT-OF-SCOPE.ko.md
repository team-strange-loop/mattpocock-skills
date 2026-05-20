# Out-of-Scope Knowledge Base

저장소의 `.out-of-scope/` 디렉터리는 거절된 기능 요청의 지속적인 기록을 저장합니다. 두 가지 목적이 있습니다.

1. **조직 기억** — 이슈가 닫힌 뒤에도 기능이 왜 거절됐는지 reasoning이 사라지지 않게 함
2. **중복 제거** — 새 이슈가 이전 거절과 일치할 때, 같은 논쟁을 반복하지 않고 이전 결정을 드러낼 수 있음

## 디렉터리 구조

```
.out-of-scope/
├── dark-mode.md
├── plugin-system.md
└── graphql-api.md
```

이슈당 파일 하나가 아니라 **concept**당 파일 하나입니다. 같은 것을 요청하는 여러 이슈는 한 파일 아래에 묶입니다.

## 파일 형식

파일은 데이터베이스 항목보다 짧은 설계 문서에 가깝게, 느슨하고 읽기 쉬운 스타일로 작성합니다. 문단, 코드 샘플, 예시를 사용해 처음 보는 사람에게 reasoning이 명확하고 유용하게 만듭니다.

```markdown
# Dark Mode

This project does not support dark mode or user-facing theming.

## Why this is out of scope

The rendering pipeline assumes a single color palette defined in
`ThemeConfig`. Supporting multiple themes would require:

- A theme context provider wrapping the entire component tree
- Per-component theme-aware style resolution
- A persistence layer for user theme preferences

This is a significant architectural change that doesn't align with the
project's focus on content authoring. Theming is a concern for downstream
consumers who embed or redistribute the output.

```ts
// The current ThemeConfig interface is not designed for runtime switching:
interface ThemeConfig {
  colors: ColorPalette; // single palette, resolved at build time
  fonts: FontStack;
}
```

## Prior requests

- #42 — "Add dark mode support"
- #87 — "Night theme for accessibility"
- #134 — "Dark theme option"
```

### 파일 이름

concept에는 짧고 설명적인 kebab-case 이름을 사용합니다: `dark-mode.md`, `plugin-system.md`, `graphql-api.md`. 디렉터리를 훑는 사람이 파일을 열지 않아도 무엇이 거절됐는지 알아볼 수 있어야 합니다.

### 이유 작성

이유는 실질적이어야 합니다. "우리는 원하지 않는다"가 아니라 왜인지 설명합니다. 좋은 이유는 다음을 참조합니다.

- 프로젝트 범위나 철학("This project focuses on X; theming is a downstream concern")
- 기술적 제약("Supporting this would require Y, which conflicts with our Z architecture")
- 전략적 결정("We chose to use A instead of B because...")

이유는 오래 유지되어야 합니다. "지금 너무 바빠서" 같은 일시적 상황은 피하십시오. 그런 것은 진짜 거절이 아니라 연기입니다.

## `.out-of-scope/`를 확인할 때

triage 중(1단계: Gather context) `.out-of-scope/`의 모든 파일을 읽습니다. 새 이슈를 평가할 때:

- 요청이 기존 out-of-scope concept과 일치하는지 확인
- 매칭은 keyword가 아니라 concept similarity 기준입니다. "night theme"은 `dark-mode.md`와 일치합니다.
- 일치가 있으면 maintainer에게 드러냅니다: "This is similar to `.out-of-scope/dark-mode.md` — we rejected this before because [reason]. Do you still feel the same way?"

maintainer는 다음 중 하나를 선택할 수 있습니다.

- **Confirm** — 새 이슈를 기존 파일의 "Prior requests" 목록에 추가한 뒤 닫음
- **Reconsider** — out-of-scope 파일을 삭제하거나 갱신하고, 이슈는 일반 triage로 진행
- **Disagree** — 이슈들이 관련은 있지만 distinct하므로 일반 triage 진행

## `.out-of-scope/`에 쓸 때

**enhancement**(bug 아님)가 `wontfix`로 거절될 때만 씁니다. 흐름:

1. maintainer가 기능 요청이 범위 밖이라고 결정
2. 일치하는 `.out-of-scope/` 파일이 이미 있는지 확인
3. 있으면: 새 이슈를 "Prior requests" 목록에 추가
4. 없으면: concept 이름, decision, reason, 첫 prior request가 담긴 새 파일 생성
5. 이슈에 결정을 설명하고 `.out-of-scope/` 파일을 언급하는 댓글 게시
6. `wontfix` 라벨로 이슈 닫기

## out-of-scope 파일 갱신 또는 제거

maintainer가 이전에 거절한 concept에 대해 마음을 바꾸면:

- `.out-of-scope/` 파일을 삭제합니다.
- 스킬이 오래된 이슈를 다시 열 필요는 없습니다. 그것들은 역사적 기록입니다.
- 재고를 촉발한 새 이슈는 일반 triage로 진행합니다.
