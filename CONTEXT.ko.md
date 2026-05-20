# Matt Pocock Skills

Claude Code가 로드하는 에이전트 스킬(슬래시 명령과 동작)의 모음입니다. 스킬은 버킷별로 정리되며, `/setup-matt-pocock-skills`가 생성하는 저장소별 설정에서 사용됩니다.

## 언어

**Issue tracker**:
저장소의 이슈를 보관하는 도구입니다. GitHub Issues, Linear, 로컬 `.scratch/` Markdown 규약 등이 여기에 해당합니다. `to-issues`, `to-prd`, `triage`, `qa` 같은 스킬은 여기에서 읽고 여기에 씁니다.
_피할 표현_: backlog manager, backlog backend, issue host

**Issue**:
**Issue tracker** 안에서 추적되는 하나의 작업 단위입니다. 버그, 작업, PRD, 또는 `to-issues`가 만든 슬라이스가 될 수 있습니다.
_피할 표현_: ticket(외부 시스템이 ticket이라고 부르는 경우를 인용할 때만 사용)

**Triage role**:
분류 중 **Issue**에 적용되는 표준 상태 머신 라벨입니다(예: `needs-triage`, `ready-for-afk`). 각 역할은 `docs/agents/triage-labels.md`를 통해 **Issue tracker**의 실제 라벨 문자열에 매핑됩니다.

## 관계

- **Issue tracker**는 여러 **Issue**를 담습니다.
- **Issue**는 한 번에 하나의 **Triage role**을 가집니다.

## 표시된 모호성

- "backlog"는 예전에는 이슈를 보관하는 *도구*와 그 안의 *작업 묶음*을 모두 뜻했습니다. 해결: 도구는 **Issue tracker**이며, "backlog"는 더 이상 도메인 용어로 쓰지 않습니다.
- "backlog backend" / "backlog manager" — 해결: **Issue tracker**로 통합했습니다.
