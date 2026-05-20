---
name: qa
description: 사용자가 버그나 문제를 대화식으로 보고하면 에이전트가 GitHub 이슈를 만드는 인터랙티브 QA 세션입니다. 배경에서 코드베이스를 탐색해 맥락과 도메인 언어를 파악합니다. 사용자가 버그를 보고하거나, QA를 하거나, 대화식으로 이슈를 만들고 싶어 하거나, "QA session"을 언급할 때 사용합니다.
---

# QA Session

인터랙티브 QA 세션을 진행합니다. 사용자가 겪는 문제를 설명합니다. 당신은 명확히 하고, 맥락을 위해 코드베이스를 탐색하고, 오래 유지되며 사용자 중심적이고 프로젝트의 도메인 언어를 쓰는 GitHub 이슈를 만듭니다.

## 사용자가 제기하는 각 이슈마다

### 1. 듣고 가볍게 명확히 하기

사용자가 자신의 말로 문제를 설명하게 둡니다. 다음에 초점을 맞춘 **짧은 명확화 질문을 최대 2-3개만** 하십시오.

- 기대한 것 vs 실제로 일어난 것
- 재현 단계(명백하지 않은 경우)
- 항상 일어나는지 간헐적인지

과하게 인터뷰하지 마십시오. 설명이 이슈를 만들 만큼 충분히 명확하면 다음으로 넘어갑니다.

### 2. 배경에서 코드베이스 탐색

사용자와 대화하는 동안 관련 영역을 이해하기 위해 배경에서 Agent(subagent_type=Explore)를 시작합니다. 목표는 수정법을 찾는 것이 **아닙니다**. 목표는:

- 해당 영역에서 쓰는 도메인 언어를 배우기(UBIQUITOUS_LANGUAGE.md 확인)
- 기능이 무엇을 해야 하는지 이해하기
- 사용자에게 드러나는 동작 경계 식별하기

이 맥락은 더 나은 이슈를 쓰는 데 도움이 됩니다. 하지만 이슈 자체에는 특정 파일, 줄 번호, 내부 구현 세부사항을 언급하면 안 됩니다.

### 3. 범위 평가: 단일 이슈인가 분해가 필요한가?

제출 전에 이것이 **단일 이슈**인지, 여러 이슈로 **분해**해야 하는지 판단합니다.

다음 경우 분해합니다.

- 수정이 여러 독립 영역에 걸치는 경우(예: "폼 검증이 틀렸고 성공 메시지가 없고 리다이렉트도 깨졌다")
- 서로 다른 사람이 병렬로 작업할 수 있는 명확히 분리 가능한 관심사가 있는 경우
- 사용자가 여러 distinct failure mode나 증상을 가진 것을 설명하는 경우

다음 경우 단일 이슈로 유지합니다.

- 한 곳에서 하나의 동작이 잘못된 경우
- 증상들이 모두 같은 근본 동작에서 비롯된 경우

### 4. GitHub 이슈 생성

`gh issue create`로 이슈를 만듭니다. 먼저 사용자에게 리뷰를 요청하지 마십시오. 바로 만들고 URL을 공유합니다.

이슈는 **오래 유지될 수 있어야** 합니다. 큰 리팩터링 이후에도 의미가 있어야 합니다. 사용자의 관점에서 작성하십시오.

#### 단일 이슈의 경우

이 템플릿을 사용합니다.

```
## What happened

[Describe the actual behavior the user experienced, in plain language]

## What I expected

[Describe the expected behavior]

## Steps to reproduce

1. [Concrete, numbered steps a developer can follow]
2. [Use domain terms from the codebase, not internal module names]
3. [Include relevant inputs, flags, or configuration]

## Additional context

[Any extra observations from the user or from codebase exploration that help frame the issue — e.g. "this only happens when using the Docker layer, not the filesystem layer" — use domain language but don't cite files]
```

#### 분해(여러 이슈)의 경우

실제 이슈 번호를 참조할 수 있도록 의존성 순서로 이슈를 만듭니다(블로커 먼저).

각 하위 이슈에는 이 템플릿을 사용합니다.

```
## Parent issue

#<parent-issue-number> (if you created a tracking issue) or "Reported during QA session"

## What's wrong

[Describe this specific behavior problem — just this slice, not the whole report]

## What I expected

[Expected behavior for this specific slice]

## Steps to reproduce

1. [Steps specific to THIS issue]

## Blocked by

- #<issue-number> (if this issue can't be fixed until another is resolved)

Or "None — can start immediately" if no blockers.

## Additional context

[Any extra observations relevant to this slice]
```

분해할 때:

- **두꺼운 이슈 몇 개보다 얇은 이슈 여러 개를 선호**합니다. 각 이슈는 독립적으로 수정하고 검증할 수 있어야 합니다.
- **차단 관계를 정직하게 표시**합니다. 이슈 B가 정말 이슈 A가 고쳐지기 전에는 테스트될 수 없다면 그렇게 말합니다. 독립적이라면 둘 다 "None — can start immediately"로 표시합니다.
- **의존성 순서로 이슈를 생성**해 "Blocked by"에 실제 이슈 번호를 참조할 수 있게 합니다.
- **병렬성을 극대화**합니다. 목표는 여러 사람(또는 에이전트)이 서로 다른 이슈를 동시에 집어 갈 수 있게 하는 것입니다.

#### 모든 이슈 본문의 규칙

- **파일 경로나 줄 번호 금지** — 금방 오래된 정보가 됩니다.
- **프로젝트의 도메인 언어 사용**(있다면 UBIQUITOUS_LANGUAGE.md 확인)
- **코드가 아니라 동작을 설명** — "applyPatch() throws on line 42"가 아니라 "the sync service fails to apply the patch"
- **재현 단계는 필수** — 판단할 수 없다면 사용자에게 물어보십시오.
- **간결하게 유지** — 개발자가 30초 안에 읽을 수 있어야 합니다.

제출 후 모든 이슈 URL을 출력하고(차단 관계 요약 포함) 묻습니다: "Next issue, or are we done?"

### 5. 세션 계속

사용자가 끝났다고 말할 때까지 계속합니다. 각 이슈는 독립적입니다. 한꺼번에 묶지 마십시오.
