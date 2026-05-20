# Issue tracker: Local Markdown

이 저장소의 이슈와 PRD는 `.scratch/`의 Markdown 파일로 존재합니다.

## 규약

- 기능 하나당 디렉터리 하나: `.scratch/<feature-slug>/`
- PRD는 `.scratch/<feature-slug>/PRD.md`
- 구현 이슈는 `.scratch/<feature-slug>/issues/<NN>-<slug>.md`이며, `01`부터 번호를 매깁니다.
- 트리아지 상태는 각 이슈 파일 상단 근처의 `Status:` 줄에 기록합니다(역할 문자열은 `triage-labels.md` 참조).
- 댓글과 대화 기록은 파일 하단의 `## Comments` 제목 아래에 덧붙입니다.

## 스킬이 "publish to the issue tracker"라고 말할 때

`.scratch/<feature-slug>/` 아래에 새 파일을 만듭니다(필요하면 디렉터리도 생성).

## 스킬이 "fetch the relevant ticket"이라고 말할 때

참조된 경로의 파일을 읽습니다. 보통 사용자가 경로나 이슈 번호를 직접 넘깁니다.
