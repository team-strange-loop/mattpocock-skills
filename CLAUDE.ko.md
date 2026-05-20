스킬은 `skills/` 아래의 버킷 폴더로 정리됩니다.

- `engineering/` — 일상적인 코드 작업
- `productivity/` — 일상적인 비코드 워크플로 도구
- `misc/` — 보관은 하지만 거의 쓰지 않는 도구
- `personal/` — 내 개인 설정에 묶여 있어 홍보하지 않는 도구
- `in-progress/` — 아직 배포 준비가 되지 않은 초안
- `deprecated/` — 더 이상 쓰지 않는 도구

`engineering/`, `productivity/`, `misc/`의 모든 스킬은 최상위 `README.md`에 참조가 있어야 하고 `.claude-plugin/plugin.json`에도 항목이 있어야 합니다. `personal/`, `in-progress/`, `deprecated/`의 스킬은 둘 중 어디에도 나타나면 안 됩니다.

최상위 `README.md`의 각 스킬 항목은 스킬 이름을 해당 `SKILL.md`로 링크해야 합니다.

각 버킷 폴더에는 버킷의 모든 스킬을 한 줄 설명과 함께 나열하는 `README.md`가 있어야 하며, 스킬 이름은 해당 `SKILL.md`로 링크해야 합니다.
