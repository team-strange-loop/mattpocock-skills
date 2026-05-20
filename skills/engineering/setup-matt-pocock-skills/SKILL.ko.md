---
name: setup-matt-pocock-skills
description: AGENTS.md/CLAUDE.md와 `docs/agents/`에 `## Agent skills` 블록을 설정해, 엔지니어링 스킬이 이 저장소의 이슈 트래커(GitHub 또는 로컬 Markdown), 트리아지 라벨 어휘, 도메인 문서 구조를 알 수 있게 합니다. `to-issues`, `to-prd`, `triage`, `diagnose`, `tdd`, `improve-codebase-architecture`, `zoom-out`을 처음 쓰기 전에 실행하거나, 이 스킬들이 이슈 트래커/트리아지 라벨/도메인 문서 맥락을 놓치는 것처럼 보일 때 실행합니다.
disable-model-invocation: true
---

# Matt Pocock의 스킬 설정

엔지니어링 스킬이 전제로 삼는 저장소별 설정을 스캐폴딩합니다.

- **Issue tracker** — 이슈가 존재하는 곳(GitHub가 기본값이며, 로컬 Markdown도 기본 지원)
- **Triage labels** — 다섯 가지 표준 트리아지 역할에 사용하는 문자열
- **Domain docs** — `CONTEXT.md`와 ADR이 있는 위치, 그리고 이를 읽는 소비자 규칙

이것은 결정론적 스크립트가 아니라 프롬프트 기반 스킬입니다. 탐색하고, 찾은 것을 제시하고, 사용자와 확인한 뒤 작성하십시오.

## 프로세스

### 1. 탐색

현재 저장소의 시작 상태를 이해합니다. 존재하는 것은 읽고, 가정하지 마십시오.

- `git remote -v`와 `.git/config` — GitHub 저장소인가? 어느 저장소인가?
- 저장소 루트의 `AGENTS.md`와 `CLAUDE.md` — 둘 중 하나가 있는가? 이미 `## Agent skills` 섹션이 있는가?
- 저장소 루트의 `CONTEXT.md`와 `CONTEXT-MAP.md`
- `docs/adr/`와 모든 `src/*/docs/adr/` 디렉터리
- `docs/agents/` — 이 스킬의 이전 출력이 이미 존재하는가?
- `.scratch/` — 로컬 Markdown 이슈 트래커 규약이 이미 쓰이고 있다는 신호

### 2. 발견 사항 제시 및 질문

있는 것과 없는 것을 요약합니다. 그런 다음 세 가지 결정을 **한 번에 하나씩** 사용자와 진행합니다. 한 섹션을 제시하고, 사용자의 답을 받은 뒤 다음으로 넘어갑니다. 세 가지를 한꺼번에 쏟아내지 마십시오.

사용자가 이 용어들을 모른다고 가정합니다. 각 섹션은 짧은 설명으로 시작합니다(무엇인지, 왜 이 스킬들이 필요한지, 선택이 달라지면 무엇이 바뀌는지). 그 다음 선택지와 기본값을 보여 줍니다.

**Section A — Issue tracker.**

> Explainer: "issue tracker"는 이 저장소의 이슈가 존재하는 곳입니다. `to-issues`, `triage`, `to-prd`, `qa` 같은 스킬은 여기에서 읽고 여기에 씁니다. 따라서 `gh issue create`를 호출해야 하는지, `.scratch/` 아래 Markdown 파일을 써야 하는지, 또는 사용자가 설명한 다른 워크플로를 따라야 하는지 알아야 합니다. 이 저장소에서 실제로 작업을 추적하는 장소를 고르십시오.

기본 자세: 이 스킬들은 GitHub용으로 설계되었습니다. `git remote`가 GitHub를 가리키면 그것을 제안합니다. `git remote`가 GitLab(`gitlab.com` 또는 self-hosted host)을 가리키면 GitLab을 제안합니다. 그렇지 않거나 사용자가 선호한다면 다음을 제안합니다.

- **GitHub** — 이슈가 저장소의 GitHub Issues에 존재합니다(`gh` CLI 사용).
- **GitLab** — 이슈가 저장소의 GitLab Issues에 존재합니다([`glab`](https://gitlab.com/gitlab-org/cli) CLI 사용).
- **Local markdown** — 이슈가 이 저장소의 `.scratch/<feature>/` 아래 파일로 존재합니다(개인 프로젝트나 remote가 없는 저장소에 적합).
- **Other**(Jira, Linear 등) — 사용자에게 워크플로를 한 문단으로 설명해 달라고 요청합니다. 스킬은 이를 자유 형식 prose로 기록합니다.

**Section B — Triage label vocabulary.**

> Explainer: `triage` 스킬이 들어오는 이슈를 처리할 때 상태 머신을 통해 이동시킵니다. 평가 필요, 리포터 응답 대기, AFK 에이전트가 집어 갈 준비 완료, 사람 구현 필요, won't fix입니다. 이를 위해서는 사용자가 실제로 설정한 문자열과 일치하는 라벨(또는 이슈 트래커의 동등한 것)을 적용해야 합니다. 저장소가 이미 다른 라벨 이름을 쓴다면(예: `needs-triage` 대신 `bug:triage`) 여기에서 매핑해 스킬이 중복 라벨을 만들지 않고 올바른 것을 적용하게 하십시오.

다섯 가지 표준 역할:

- `needs-triage` — maintainer가 평가해야 함
- `needs-info` — 리포터의 추가 정보를 기다림
- `ready-for-agent` — 완전히 명세화됨, AFK-ready(에이전트가 인간 맥락 없이 집어 갈 수 있음)
- `ready-for-human` — 사람 구현이 필요함
- `wontfix` — 처리하지 않을 예정

기본값: 각 역할의 문자열은 역할 이름과 같습니다. 사용자가 어떤 것을 override하고 싶은지 묻습니다. 이슈 트래커에 기존 라벨이 없다면 기본값으로 충분합니다.

**Section C — Domain docs.**

> Explainer: 일부 스킬(`improve-codebase-architecture`, `diagnose`, `tdd`)은 프로젝트의 도메인 언어를 배우기 위해 `CONTEXT.md`를 읽고, 과거 아키텍처 결정을 위해 `docs/adr/`를 읽습니다. 저장소에 하나의 전역 컨텍스트가 있는지, 여러 컨텍스트가 있는지(예: frontend/backend 컨텍스트가 분리된 monorepo) 알아야 올바른 위치를 봅니다.

구조를 확인합니다.

- **Single-context** — 저장소 루트에 하나의 `CONTEXT.md` + `docs/adr/`가 있습니다. 대부분의 저장소가 이렇습니다.
- **Multi-context** — 루트의 `CONTEXT-MAP.md`가 컨텍스트별 `CONTEXT.md` 파일을 가리킵니다(보통 monorepo).

### 3. 확인 및 편집

사용자에게 다음 초안을 보여 줍니다.

- 편집할 `CLAUDE.md` / `AGENTS.md`에 추가할 `## Agent skills` 블록(선택 규칙은 4단계 참조)
- `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`의 내용

작성 전에 사용자가 편집할 수 있게 합니다.

### 4. 작성

**편집할 파일 선택:**

- `CLAUDE.md`가 있으면 그것을 편집합니다.
- 아니면 `AGENTS.md`가 있으면 그것을 편집합니다.
- 둘 다 없으면 사용자에게 어느 것을 만들지 묻습니다. 대신 고르지 마십시오.

`CLAUDE.md`가 이미 있을 때 `AGENTS.md`를 만들지 마십시오(반대도 마찬가지). 항상 이미 있는 파일을 편집합니다.

선택된 파일에 `## Agent skills` 블록이 이미 있으면 중복으로 덧붙이지 말고 제자리에서 내용을 갱신합니다. 주변 섹션의 사용자 편집을 덮어쓰지 마십시오.

블록:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout — "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

그 다음 이 스킬 폴더의 seed 템플릿을 시작점으로 삼아 세 문서 파일을 작성합니다.

- [issue-tracker-github.md](./issue-tracker-github.md) — GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md) — GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md) — local-markdown issue tracker
- [triage-labels.md](./triage-labels.md) — label mapping
- [domain.md](./domain.md) — domain doc consumer rules + layout

"other" 이슈 트래커의 경우 사용자의 설명을 바탕으로 `docs/agents/issue-tracker.md`를 처음부터 작성합니다.

### 5. 완료

설정이 완료되었고 어떤 엔지니어링 스킬들이 이제 이 파일들을 읽을지 사용자에게 말합니다. 나중에 `docs/agents/*.md`를 직접 편집할 수 있다고 언급합니다. 이 스킬을 다시 실행해야 하는 경우는 이슈 트래커를 바꾸거나 처음부터 다시 시작하고 싶을 때뿐입니다.
