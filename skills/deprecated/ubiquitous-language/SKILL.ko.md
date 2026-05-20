---
name: ubiquitous-language
description: 현재 대화에서 DDD 스타일의 보편 언어 용어집을 추출하고, 모호성을 표시하며, 표준 용어를 제안합니다. UBIQUITOUS_LANGUAGE.md에 저장합니다. 사용자가 도메인 용어를 정의하거나, 용어집을 만들거나, 용어를 단단히 하거나, 보편 언어를 만들고 싶어 하거나, "domain model" 또는 "DDD"를 언급할 때 사용합니다.
disable-model-invocation: true
---

# Ubiquitous Language

현재 대화에서 도메인 용어를 추출하고 정식화해 일관된 용어집으로 만들고, 로컬 파일에 저장합니다.

## 프로세스

1. **대화 스캔**: 도메인과 관련된 명사, 동사, 개념을 찾습니다.
2. **문제 식별**:
   - 같은 단어가 서로 다른 개념에 쓰임(모호성)
   - 서로 다른 단어가 같은 개념에 쓰임(동의어)
   - 흐릿하거나 과부하된 용어
3. **표준 용어집 제안**: 의견 있는 용어 선택을 제안합니다.
4. **작업 디렉터리의 `UBIQUITOUS_LANGUAGE.md`에 작성**: 아래 형식을 사용합니다.
5. **대화 안에 요약 출력**

## 출력 형식

다음 구조로 `UBIQUITOUS_LANGUAGE.md` 파일을 작성합니다.

```md
# Ubiquitous Language

## Order lifecycle

| Term        | Definition                                              | Aliases to avoid      |
| ----------- | ------------------------------------------------------- | --------------------- |
| **Order**   | A customer's request to purchase one or more items      | Purchase, transaction |
| **Invoice** | A request for payment sent to a customer after delivery | Bill, payment request |

## People

| Term         | Definition                                  | Aliases to avoid       |
| ------------ | ------------------------------------------- | ---------------------- |
| **Customer** | A person or organization that places orders | Client, buyer, account |
| **User**     | An authentication identity in the system    | Login, account         |

## Relationships

- An **Invoice** belongs to exactly one **Customer**
- An **Order** produces one or more **Invoices**

## Example dialogue

> **Dev:** "When a **Customer** places an **Order**, do we create the **Invoice** immediately?"
> **Domain expert:** "No — an **Invoice** is only generated once a **Fulfillment** is confirmed. A single **Order** can produce multiple **Invoices** if items ship in separate **Shipments**."
> **Dev:** "So if a **Shipment** is cancelled before dispatch, no **Invoice** exists for it?"
> **Domain expert:** "Exactly. The **Invoice** lifecycle is tied to the **Fulfillment**, not the **Order**."

## Flagged ambiguities

- "account" was used to mean both **Customer** and **User** — these are distinct concepts: a **Customer** places orders, while a **User** is an authentication identity that may or may not represent a **Customer**.
```

## 규칙

- **의견 있게 하십시오.** 같은 개념에 여러 단어가 있다면 가장 좋은 것을 고르고 나머지는 피해야 할 별칭으로 나열합니다.
- **충돌을 명시적으로 표시하십시오.** 대화에서 용어가 모호하게 쓰였다면 "Flagged ambiguities" 섹션에서 명확한 권고와 함께 지적합니다.
- **도메인 전문가에게 관련 있는 용어만 포함하십시오.** 도메인 언어에서 의미가 있지 않은 모듈명이나 클래스명은 건너뜁니다.
- **정의를 단단하게 유지하십시오.** 최대 한 문장입니다. 무엇을 하는지가 아니라 무엇인지 정의합니다.
- **관계를 보여 주십시오.** 굵은 용어명을 사용하고, 명백한 경우 cardinality를 표현합니다.
- **도메인 용어만 포함하십시오.** 배열, 함수, 엔드포인트 같은 일반 프로그래밍 개념은 도메인 특화 의미가 없는 한 제외합니다.
- **자연스러운 묶음이 생기면 여러 표로 그룹화하십시오**(예: 하위 도메인, 라이프사이클, 행위자별). 각 그룹은 자체 제목과 표를 가집니다. 모든 용어가 하나의 응집된 도메인에 속한다면 표 하나로 충분합니다. 억지로 나누지 마십시오.
- **예시 대화를 작성하십시오.** 개발자와 도메인 전문가 사이의 짧은 대화(3-5회 교환)로, 용어들이 자연스럽게 상호작용하는 방식을 보여 줍니다. 대화는 관련 개념 사이의 경계를 명확히 하고 용어가 정확히 쓰이는 모습을 보여야 합니다.

<example>

## Example dialogue

> **Dev:** "How do I test the **sync service** without Docker?"

> **Domain expert:** "Provide the **filesystem layer** instead of the **Docker layer**. It implements the same **Sandbox service** interface but uses a local directory as the **sandbox**."

> **Dev:** "So **sync-in** still creates a **bundle** and unpacks it?"

> **Domain expert:** "Exactly. The **sync service** doesn't know which layer it's talking to. It calls `exec` and `copyIn` — the **filesystem layer** just runs those as local shell commands."

</example>

## 다시 실행

같은 대화에서 다시 호출되면:

1. 기존 `UBIQUITOUS_LANGUAGE.md`를 읽습니다.
2. 이후 논의에서 나온 새 용어를 통합합니다.
3. 이해가 발전했다면 정의를 갱신합니다.
4. 새 모호성을 다시 표시합니다.
5. 새 용어를 반영하도록 예시 대화를 다시 씁니다.
