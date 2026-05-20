# Issue tracker: GitHub

이 저장소의 이슈와 PRD는 GitHub issues에 존재합니다. 모든 작업에는 `gh` CLI를 사용하십시오.

## 규약

- **이슈 생성**: `gh issue create --title "..." --body "..."`. 여러 줄 본문에는 heredoc을 사용합니다.
- **이슈 읽기**: `gh issue view <number> --comments`, 댓글은 `jq`로 필터링하고 라벨도 함께 가져옵니다.
- **이슈 목록**: 적절한 `--label`과 `--state` 필터와 함께 `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`
- **이슈에 댓글 달기**: `gh issue comment <number> --body "..."`
- **라벨 적용 / 제거**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **닫기**: `gh issue close <number> --comment "..."`

저장소는 `git remote -v`에서 추론합니다. clone 안에서 실행하면 `gh`가 자동으로 처리합니다.

## 스킬이 "publish to the issue tracker"라고 말할 때

GitHub 이슈를 만드십시오.

## 스킬이 "fetch the relevant ticket"이라고 말할 때

`gh issue view <number> --comments`를 실행하십시오.
