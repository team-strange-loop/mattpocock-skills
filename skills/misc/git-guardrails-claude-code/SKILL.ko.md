---
name: git-guardrails-claude-code
description: Claude Code 훅을 설정해 위험한 git 명령(push, reset --hard, clean, branch -D 등)이 실행되기 전에 차단합니다. 사용자가 파괴적인 git 작업을 막거나, git 안전 훅을 추가하거나, Claude Code에서 git push/reset을 막고 싶어 할 때 사용합니다.
---

# Git 가드레일 설정

Claude가 위험한 git 명령을 실행하기 전에 가로채고 차단하는 PreToolUse 훅을 설정합니다.

## 차단되는 것

- `git push`(`--force`를 포함한 모든 변형)
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

차단되면 Claude는 이 명령에 접근할 권한이 없다는 메시지를 보게 됩니다.

## 단계

### 1. 범위 묻기

사용자에게 묻습니다: **이 프로젝트에만** 설치할지(`.claude/settings.json`), **모든 프로젝트에** 설치할지(`~/.claude/settings.json`)?

### 2. 훅 스크립트 복사

번들 스크립트 위치: [scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

범위에 따라 대상 위치로 복사합니다.

- **Project**: `.claude/hooks/block-dangerous-git.sh`
- **Global**: `~/.claude/hooks/block-dangerous-git.sh`

`chmod +x`로 실행 가능하게 만듭니다.

### 3. 설정에 훅 추가

적절한 설정 파일에 추가합니다.

**Project** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**Global** (`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

설정 파일이 이미 있으면 기존 `hooks.PreToolUse` 배열에 훅을 병합합니다. 다른 설정을 덮어쓰지 마십시오.

### 4. 커스터마이징 묻기

차단 목록에서 패턴을 추가하거나 제거하고 싶은지 사용자에게 묻습니다. 답에 맞춰 복사한 스크립트를 편집합니다.

### 5. 검증

빠른 테스트를 실행합니다.

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

종료 코드 2로 끝나고 stderr에 BLOCKED 메시지를 출력해야 합니다.
