# Agent Brief 작성

agent brief는 이슈가 `ready-for-agent`로 이동할 때 GitHub 이슈에 게시되는 구조화된 댓글입니다. AFK 에이전트가 작업 기준으로 삼는 authoritative specification입니다. 원래 이슈 본문과 논의는 맥락이고, agent brief가 계약입니다.

## 원칙

### 정밀함보다 내구성

이슈는 `ready-for-agent` 상태로 며칠 또는 몇 주 머물 수 있습니다. 그 사이 코드베이스는 바뀝니다. 파일이 rename, move, refactor되어도 유용하도록 brief를 작성하십시오.

- **Do** interface, type, behavioral contract를 설명
- **Do** 에이전트가 찾아보거나 수정해야 할 구체적인 type, function signature, config shape를 이름 붙임
- **Don't** 파일 경로 참조 — 오래됩니다
- **Don't** 줄 번호 참조
- **Don't** 현재 구현 구조가 그대로 유지될 것이라고 가정

### 절차가 아니라 동작

시스템이 **무엇을** 해야 하는지 설명하십시오. **어떻게** 구현할지는 설명하지 마십시오. 에이전트는 코드베이스를 새로 탐색하고 자체 구현 결정을 내릴 것입니다.

- **Good:** "The `SkillConfig` type should accept an optional `schedule` field of type `CronExpression`"
- **Bad:** "Open src/types/skill.ts and add a schedule field on line 42"
- **Good:** "When a user runs `/triage` with no arguments, they should see a summary of issues needing attention"
- **Bad:** "Add a switch statement in the main handler function"

### 완전한 acceptance criteria

에이전트는 언제 끝났는지 알아야 합니다. 모든 agent brief에는 구체적이고 테스트 가능한 acceptance criteria가 있어야 합니다. 각 기준은 독립적으로 검증 가능해야 합니다.

- **Good:** "Running `gh issue list --label needs-triage` returns issues that have been through initial classification"
- **Bad:** "Triage should work correctly"

### 명시적인 범위 경계

범위 밖을 명시하십시오. 에이전트가 금칠하거나 인접 기능에 대해 가정하는 것을 막습니다.

## 템플릿

```markdown
## Agent Brief

**Category:** bug / enhancement
**Summary:** one-line description of what needs to happen

**Current behavior:**
Describe what happens now. For bugs, this is the broken behavior.
For enhancements, this is the status quo the feature builds on.

**Desired behavior:**
Describe what should happen after the agent's work is complete.
Be specific about edge cases and error conditions.

**Key interfaces:**
- `TypeName` — what needs to change and why
- `functionName()` return type — what it currently returns vs what it should return
- Config shape — any new configuration options needed

**Acceptance criteria:**
- [ ] Specific, testable criterion 1
- [ ] Specific, testable criterion 2
- [ ] Specific, testable criterion 3

**Out of scope:**
- Thing that should NOT be changed or addressed in this issue
- Adjacent feature that might seem related but is separate
```

## 예시

### 좋은 agent brief(버그)

```markdown
## Agent Brief

**Category:** bug
**Summary:** Skill description truncation drops mid-word, producing broken output

**Current behavior:**
When a skill description exceeds 1024 characters, it is truncated at exactly
1024 characters regardless of word boundaries. This produces descriptions
that end mid-word (e.g. "Use when the user wants to confi").

**Desired behavior:**
Truncation should break at the last word boundary before 1024 characters
and append "..." to indicate truncation.

**Key interfaces:**
- The `SkillMetadata` type's `description` field — no type change needed,
  but the validation/processing logic that populates it needs to respect
  word boundaries
- Any function that reads SKILL.md frontmatter and extracts the description

**Acceptance criteria:**
- [ ] Descriptions under 1024 chars are unchanged
- [ ] Descriptions over 1024 chars are truncated at the last word boundary
      before 1024 chars
- [ ] Truncated descriptions end with "..."
- [ ] The total length including "..." does not exceed 1024 chars

**Out of scope:**
- Changing the 1024 char limit itself
- Multi-line description support
```

### 좋은 agent brief(enhancement)

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** Add `.out-of-scope/` directory support for tracking rejected feature requests

**Current behavior:**
When a feature request is rejected, the issue is closed with a `wontfix` label
and a comment. There is no persistent record of the decision or reasoning.
Future similar requests require the maintainer to recall or search for the
prior discussion.

**Desired behavior:**
Rejected feature requests should be documented in `.out-of-scope/<concept>.md`
files that capture the decision, reasoning, and links to all issues that
requested the feature. When triaging new issues, these files should be
checked for matches.

**Key interfaces:**
- Markdown file format in `.out-of-scope/` — each file should have a
  `# Concept Name` heading, a `**Decision:**` line, a `**Reason:**` line,
  and a `**Prior requests:**` list with issue links
- The triage workflow should read all `.out-of-scope/*.md` files early
  and match incoming issues against them by concept similarity

**Acceptance criteria:**
- [ ] Closing a feature as wontfix creates/updates a file in `.out-of-scope/`
- [ ] The file includes the decision, reasoning, and link to the closed issue
- [ ] If a matching `.out-of-scope/` file already exists, the new issue is
      appended to its "Prior requests" list rather than creating a duplicate
- [ ] During triage, existing `.out-of-scope/` files are checked and surfaced
      when a new issue matches a prior rejection

**Out of scope:**
- Automated matching (human confirms the match)
- Reopening previously rejected features
- Bug reports (only enhancement rejections go to `.out-of-scope/`)
```

### 나쁜 agent brief

```markdown
## Agent Brief

**Summary:** Fix the triage bug

**What to do:**
The triage thing is broken. Look at the main file and fix it.
The function around line 150 has the issue.

**Files to change:**
- src/triage/handler.ts (line 150)
- src/types.ts (line 42)
```

나쁜 이유:
- category 없음
- 설명이 모호함("the triage thing is broken")
- 오래될 파일 경로와 줄 번호를 참조함
- acceptance criteria 없음
- 범위 경계 없음
- current vs desired behavior 설명 없음
