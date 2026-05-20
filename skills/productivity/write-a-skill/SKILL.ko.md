---
name: write-a-skill
description: 적절한 구조, 점진적 공개, 번들 리소스를 갖춘 새 에이전트 스킬을 만듭니다. 사용자가 새 스킬을 만들거나, 작성하거나, 구축하고 싶어 할 때 사용합니다.
---

# 스킬 작성

## 프로세스

1. **요구사항 수집** - 사용자에게 묻는다:
   - 이 스킬은 어떤 작업/도메인을 다루는가?
   - 어떤 구체적인 사용 사례를 처리해야 하는가?
   - 실행 가능한 스크립트가 필요한가, 아니면 지침만 필요한가?
   - 포함할 참고 자료가 있는가?

2. **스킬 초안 작성** - 다음을 만든다:
   - 간결한 지침이 담긴 SKILL.md
   - 내용이 500줄을 넘는 경우 추가 참고 파일
   - 결정론적 작업이 필요한 경우 유틸리티 스크립트

3. **사용자와 리뷰** - 초안을 보여 주고 묻는다:
   - 사용 사례를 충분히 다루는가?
   - 빠졌거나 불명확한 부분이 있는가?
   - 어떤 섹션을 더 자세히 또는 덜 자세히 해야 하는가?

## 스킬 구조

```
skill-name/
├── SKILL.md           # 주요 지침(필수)
├── REFERENCE.md       # 상세 문서(필요한 경우)
├── EXAMPLES.md        # 사용 예시(필요한 경우)
└── scripts/           # 유틸리티 스크립트(필요한 경우)
    └── helper.js
```

## SKILL.md 템플릿

```md
---
name: skill-name
description: Brief description of capability. Use when [specific triggers].
---

# Skill Name

## Quick start

[Minimal working example]

## Workflows

[Step-by-step processes with checklists for complex tasks]

## Advanced features

[Link to separate files: See [REFERENCE.md](REFERENCE.md)]
```

## 설명 요구사항

description은 에이전트가 어떤 스킬을 로드할지 결정할 때 **볼 수 있는 유일한 내용**입니다. 시스템 프롬프트에서 설치된 다른 모든 스킬과 함께 노출됩니다. 에이전트는 이 설명을 읽고 사용자의 요청에 맞는 스킬을 고릅니다.

**목표**: 에이전트가 다음을 알 수 있을 만큼만 정보를 제공합니다.

1. 이 스킬이 제공하는 능력
2. 언제/왜 트리거해야 하는지(구체적인 키워드, 맥락, 파일 유형)

**형식**:

- 최대 1024자
- 3인칭으로 작성
- 첫 문장: 무엇을 하는지
- 둘째 문장: "Use when [specific triggers]"

**좋은 예시**:

```
Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.
```

**나쁜 예시**:

```
Helps with documents.
```

나쁜 예시는 에이전트가 이 스킬을 다른 문서 스킬과 구분할 방법을 주지 않습니다.

## 스크립트를 추가할 때

다음 경우 유틸리티 스크립트를 추가합니다.

- 작업이 결정론적일 때(검증, 포맷팅)
- 같은 코드가 반복해서 생성될 때
- 오류를 명시적으로 처리해야 할 때

스크립트는 생성 코드보다 토큰을 절약하고 신뢰성을 높입니다.

## 파일을 나눌 때

다음 경우 별도 파일로 나눕니다.

- SKILL.md가 100줄을 넘을 때
- 내용이 뚜렷이 다른 도메인으로 나뉠 때(재무 vs 영업 스키마)
- 고급 기능이 드물게 필요할 때

## 리뷰 체크리스트

초안을 작성한 뒤 확인합니다.

- [ ] 설명에 트리거("Use when...")가 포함되어 있는가
- [ ] SKILL.md가 100줄 미만인가
- [ ] 시간에 민감한 정보가 없는가
- [ ] 용어가 일관적인가
- [ ] 구체적인 예시가 포함되어 있는가
- [ ] 참조가 한 단계 깊이인가
