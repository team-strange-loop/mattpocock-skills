# Deep Modules

"A Philosophy of Software Design"에서:

**Deep module** = 작은 인터페이스 + 많은 구현

```
┌─────────────────────┐
│   Small Interface   │  ← Few methods, simple params
├─────────────────────┤
│                     │
│                     │
│  Deep Implementation│  ← Complex logic hidden
│                     │
│                     │
└─────────────────────┘
```

**Shallow module** = 큰 인터페이스 + 적은 구현(피할 것)

```
┌─────────────────────────────────┐
│       Large Interface           │  ← Many methods, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← Just passes through
└─────────────────────────────────┘
```

인터페이스를 설계할 때 묻습니다.

- 메서드 수를 줄일 수 있는가?
- 파라미터를 단순화할 수 있는가?
- 더 많은 복잡성을 내부에 숨길 수 있는가?
