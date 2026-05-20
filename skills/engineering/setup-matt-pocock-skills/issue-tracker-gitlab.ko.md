# Issue tracker: GitLab

이 저장소의 이슈와 PRD는 GitLab issues에 존재합니다. 모든 작업에는 [`glab`](https://gitlab.com/gitlab-org/cli) CLI를 사용하십시오.

## 규약

- **이슈 생성**: `glab issue create --title "..." --description "..."`. 여러 줄 description에는 heredoc을 사용합니다. 편집기를 열려면 `--description -`를 넘깁니다.
- **이슈 읽기**: `glab issue view <number> --comments`. 기계가 읽을 수 있는 출력에는 `-F json`을 사용합니다.
- **이슈 목록**: 적절한 `--label` 필터와 함께 `glab issue list -F json`.
- **이슈에 댓글 달기**: `glab issue note <number> --message "..."`. GitLab은 댓글을 "notes"라고 부릅니다.
- **라벨 적용 / 제거**: `glab issue update <number> --label "..."` / `--unlabel "..."`. 여러 라벨은 쉼표로 구분하거나 플래그를 반복할 수 있습니다.
- **닫기**: `glab issue close <number>`. `glab issue close`는 닫는 댓글을 받지 않으므로, 먼저 `glab issue note <number> --message "..."`로 설명을 게시한 뒤 닫습니다.
- **Merge requests**: GitLab은 PR을 "merge requests"라고 부릅니다. `glab mr create`, `glab mr view`, `glab mr note` 등을 사용합니다. 형태는 `gh pr ...`와 같지만 `pr` 대신 `mr`, `comment`/`--body` 대신 `note`/`--message`를 씁니다.

저장소는 `git remote -v`에서 추론합니다. clone 안에서 실행하면 `glab`이 자동으로 처리합니다.

## 스킬이 "publish to the issue tracker"라고 말할 때

GitLab 이슈를 만드십시오.

## 스킬이 "fetch the relevant ticket"이라고 말할 때

`glab issue view <number> --comments`를 실행하십시오.
