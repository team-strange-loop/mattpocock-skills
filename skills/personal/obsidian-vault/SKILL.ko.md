---
name: obsidian-vault
description: 위키링크와 인덱스 노트를 사용하는 Obsidian 볼트에서 노트를 검색, 생성, 관리합니다. 사용자가 Obsidian에서 노트를 찾거나, 만들거나, 정리하고 싶어 할 때 사용합니다.
---

# Obsidian Vault

## 볼트 위치

`/mnt/d/Obsidian Vault/AI Research/`

대체로 루트 수준에 평평하게 놓여 있습니다.

## 이름 규칙

- **Index notes**: 관련 주제를 모읍니다(예: `Ralph Wiggum Index.md`, `Skills Index.md`, `RAG Index.md`).
- 모든 노트 이름은 **Title Case**를 사용합니다.
- 정리를 위해 폴더를 쓰지 않습니다. 대신 링크와 인덱스 노트를 사용합니다.

## 링크

- Obsidian `[[wikilinks]]` 문법을 사용합니다: `[[Note Title]]`
- 노트 하단에는 의존/관련 노트로 가는 링크를 둡니다.
- 인덱스 노트는 `[[wikilinks]]` 목록일 뿐입니다.

## 워크플로

### 노트 검색

```bash
# 파일명으로 검색
find "/mnt/d/Obsidian Vault/AI Research/" -name "*.md" | grep -i "keyword"

# 내용으로 검색
grep -rl "keyword" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"
```

또는 Grep/Glob 도구를 볼트 경로에 직접 사용합니다.

### 새 노트 만들기

1. 파일명은 **Title Case**를 사용합니다.
2. 볼트 규칙에 맞춰 하나의 학습 단위로 내용을 작성합니다.
3. 하단에 관련 노트로 가는 `[[wikilinks]]`를 추가합니다.
4. 번호가 매겨진 시퀀스의 일부라면 계층적 번호 체계를 사용합니다.

### 관련 노트 찾기

백링크를 찾기 위해 볼트 전체에서 `[[Note Title]]`을 검색합니다.

```bash
grep -rl "\\[\\[Note Title\\]\\]" "/mnt/d/Obsidian Vault/AI Research/"
```

### 인덱스 노트 찾기

```bash
find "/mnt/d/Obsidian Vault/AI Research/" -name "*Index*"
```
