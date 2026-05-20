---
name: review
description: 고정된 지점(커밋, 브랜치, 태그, merge-base) 이후의 변경을 두 축으로 리뷰합니다. Standards(코드가 이 저장소의 문서화된 코딩 표준을 따르는가?)와 Spec(코드가 원래 이슈/PRD가 요구한 것을 충족하는가?)입니다. 두 리뷰를 병렬 서브에이전트로 실행하고 나란히 보고합니다. 사용자가 브랜치, PR, 진행 중인 변경을 리뷰하고 싶어 하거나 "review since X"를 요청할 때 사용합니다.
---

# Review

사용자가 제공한 고정 지점과 `HEAD` 사이의 diff를 두 축으로 리뷰합니다.

- **Standards** — 코드가 이 저장소의 문서화된 코딩 표준을 따르는가?
- **Spec** — 코드가 원래 이슈 / PRD / 명세를 충실히 구현하는가?

두 축은 **병렬 서브에이전트**로 실행해 서로의 컨텍스트를 오염시키지 않게 한 뒤, 이 스킬이 결과를 모읍니다.

이슈 트래커는 제공되어 있어야 합니다. `docs/agents/issue-tracker.md`가 없다면 `/setup-matt-pocock-skills`를 실행하십시오.

## 프로세스

### 1. 고정 지점 고정

사용자가 말한 것이 무엇이든 고정 지점입니다. 커밋 SHA, 브랜치 이름, 태그, `main`, `HEAD~5` 등이 될 수 있습니다. 의견을 덧붙이지 말고 그대로 넘기십시오. 지정하지 않았다면 묻습니다: "Review against what — a branch, a commit, or `main`?" 답을 얻기 전에는 진행하지 마십시오.

diff 명령을 한 번 포착합니다: `git diff <fixed-point>...HEAD`(세 점이므로 merge-base와 비교). 커밋 목록도 `git log <fixed-point>..HEAD --oneline`으로 기록합니다.

### 2. 명세 출처 식별

원래 명세를 다음 순서로 찾습니다.

1. 커밋 메시지의 이슈 참조(`#123`, `Closes #45`, GitLab `!67` 등) — `docs/agents/issue-tracker.md`의 워크플로로 가져옵니다.
2. 사용자가 인자로 전달한 경로.
3. `docs/`, `specs/`, `.scratch/` 아래에서 브랜치 이름이나 기능과 일치하는 PRD/명세 파일.
4. 아무것도 찾지 못하면 사용자에게 명세가 어디 있는지 묻습니다. 없다고 하면 **Spec** 서브에이전트는 건너뛰고 "no spec available"을 보고합니다.

### 3. 표준 출처 식별

코드를 어떻게 작성해야 하는지 문서화한 저장소 안의 모든 것. 흔한 위치:

- `CLAUDE.md`, `AGENTS.md`
- `CONTRIBUTING.md`
- `CONTEXT.md`, `CONTEXT-MAP.md`, 컨텍스트별 `CONTEXT.md` 파일
- `docs/adr/`(아키텍처 결정은 표준입니다)
- `.editorconfig`, `eslint.config.*`, `biome.json`, `prettier.config.*`, `tsconfig.json`(도구가 강제하는 표준입니다. 기록은 하되 도구가 이미 확인하는 것을 다시 확인하지 마십시오)
- 저장소 루트나 `docs/` 아래의 `STYLE.md`, `STANDARDS.md`, `STYLEGUIDE.md` 또는 유사 파일

파일 목록을 모읍니다. **Standards** 서브에이전트가 이를 읽습니다.

### 4. 두 서브에이전트를 병렬 실행

두 개의 `Agent` 도구 호출이 담긴 단일 메시지를 보냅니다. 둘 다 `general-purpose` 서브에이전트를 사용합니다.

**Standards 서브에이전트 프롬프트** — 포함할 것:

- 전체 diff 명령과 커밋 목록.
- 3단계에서 찾은 표준 출처 파일 목록.
- 지시: "Read the standards docs. Then read the diff. Report — per file/hunk where relevant — every place the diff violates a documented standard. Cite the standard (file + the rule). Distinguish hard violations from judgement calls. Skip anything tooling enforces. Under 400 words."

**Spec 서브에이전트 프롬프트** — 포함할 것:

- diff 명령과 커밋 목록.
- 명세 경로 또는 가져온 내용.
- 지시: "Read the spec. Then read the diff. Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

명세가 없으면 Spec 서브에이전트를 건너뛰고 최종 보고서에 이를 적습니다.

### 5. 종합

두 보고서를 `## Standards`와 `## Spec` 제목 아래에 그대로 또는 가볍게 정리해 제시합니다. findings를 병합하거나 다시 순위 매기지 마십시오. 두 축은 사용자가 독립적으로 볼 수 있도록 의도적으로 분리되어 있습니다.

마지막에는 한 줄 요약을 붙입니다: 축별 총 findings 수와, 표시된 것 중 최악의 단일 이슈(있다면).

## 왜 두 축인가

변경은 한 축을 통과하고 다른 축을 실패할 수 있습니다.

- 모든 표준을 따르지만 잘못된 것을 구현한 코드 → **Standards pass, Spec fail.**
- 이슈가 요구한 것을 정확히 수행하지만 프로젝트 관례를 깨는 코드 → **Spec pass, Standards fail.**

분리해서 보고하면 한 축이 다른 축을 가리는 일을 막을 수 있습니다.
