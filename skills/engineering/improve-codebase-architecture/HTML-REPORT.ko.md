# HTML Report Format

아키텍처 리뷰는 OS 임시 디렉터리에 단일 self-contained HTML 파일로 렌더링됩니다. Tailwind와 Mermaid는 모두 CDN에서 가져옵니다. Mermaid는 graph-shaped diagram을 안정적으로 처리하고, 직접 만든 div와 inline SVG는 더 editorial한 visual(mass diagram, cross-section)을 처리합니다. 둘을 섞으십시오. 모든 것을 Mermaid에 의존하면 금방 일반적으로 보입니다.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture review — {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* small custom layer for things Tailwind doesn't cover cleanly:
         dashed seam lines, hand-drawn-feeling arrow heads, etc. */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## Header

저장소 이름, 날짜, compact legend: solid box = module, dashed line = seam, red arrow = leakage, thick dark box = deep module. 소개 문단은 넣지 마십시오. 곧바로 후보로 들어갑니다.

## Candidate card

diagram이 무게를 져야 합니다. prose는 짧고 plain하며, [LANGUAGE.md](LANGUAGE.md)의 용어를 과장 없이 사용합니다.

각 후보는 하나의 `<article>`입니다.

- **Title** — 짧고 deepening 이름을 붙임(예: "Collapse the Order intake pipeline")
- **Badge row** — recommendation strength(`Strong` = emerald, `Worth exploring` = amber, `Speculative` = slate), dependency category tag(`in-process`, `local-substitutable`, `ports & adapters`, `mock`)
- **Files** — monospace list, `font-mono text-sm`
- **Before / After diagram** — 중심 요소. 두 column을 side by side로 둡니다. 아래 pattern 참조.
- **Problem** — 한 문장. 무엇이 아픈지.
- **Solution** — 한 문장. 무엇이 바뀌는지.
- **Wins** — bullet, 6단어 이하. 예: "Tests hit one interface", "Pricing logic stops leaking", "Delete 4 shallow wrappers".
- **ADR callout**(해당하는 경우) — amber tint box 안의 한 줄.

설명 문단을 넣지 마십시오. diagram이 문단을 필요로 한다면 diagram을 다시 그리십시오.

## Diagram patterns

후보에 맞는 pattern을 고릅니다. 섞어서 사용합니다. 모든 diagram을 같은 모양으로 만들지 마십시오. 다양성이 포인트의 일부입니다.

### Mermaid graph(dependency / call flow의 주력)

핵심이 "X calls Y calls Z, and look at the mess"라면 Mermaid `flowchart` 또는 `graph`를 사용합니다. Tailwind-styled card로 감싸서 갑자기 떨어진 것처럼 보이지 않게 합니다. classDef로 leakage edge는 red, deep module은 dark로 칠합니다. "before: 6 round-trips; after: 1"에는 sequence diagram이 잘 맞습니다.

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.leak.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### 직접 만든 boxes-and-arrows(Mermaid layout이 방해될 때)

module은 border와 label이 있는 `<div>`로 표시합니다. arrow는 relative container 위에 absolute로 배치한 inline SVG `<line>` 또는 `<path>`입니다. "after" diagram이 greyed-out internals가 들어간 두꺼운 border의 deep module처럼 느껴져야 할 때 사용합니다. Mermaid는 그 무게감을 잘 렌더링하지 못합니다.

### Cross-section(layered shallowness에 좋음)

수평 band(`h-12 border-l-4`)를 쌓아 call이 통과하는 layer를 보여 줍니다. Before: 아무것도 하지 않는 얇은 layer 6개. After: 통합된 responsibility로 라벨 붙은 두꺼운 band 1개.

### Mass diagram("interface as wide as implementation"에 좋음)

module당 두 rectangle을 둡니다. 하나는 interface surface area, 하나는 implementation입니다. Before: interface rectangle이 implementation rectangle만큼 거의 큼(shallow). After: interface rectangle은 짧고 implementation rectangle은 큼(deep).

### Call-graph collapse

Before: nested box로 렌더링된 function call tree. After: 같은 tree가 하나의 box로 collapse되고, 이제 internal이 된 call은 그 안에서 흐리게 표시됩니다.

## Style guidance

- corporate dashboard가 아니라 editorial 쪽으로 기울입니다. 넉넉한 whitespace. heading에는 serif 선택 가능(`font-serif`가 stone/slate와 잘 어울림).
- 색은 아껴 씁니다: accent 하나(emerald 또는 indigo)와 leakage용 red, warning용 amber.
- diagram은 약 320px 높이로 유지해 before/after가 side by side로 스크롤 없이 편하게 보이게 합니다.
- diagram 안 module label에는 `text-xs uppercase tracking-wider`를 사용합니다. UI가 아니라 schematic처럼 읽혀야 합니다.
- script는 Tailwind CDN과 Mermaid ESM import뿐입니다. 보고서는 그 외 static입니다. Mermaid 자체 rendering 외의 app code나 interactivity는 없습니다.

## Top recommendation section

더 큰 카드 하나. 후보 이름, 이유 한 문장, 해당 카드로 가는 anchor link. 그게 전부입니다.

## Tone

Plain English, concise. 하지만 아키텍처 명사와 동사는 [LANGUAGE.md](LANGUAGE.md)에서 그대로 가져옵니다. 간결함을 핑계로 표류하지 마십시오.

**정확히 사용:** module, interface, implementation, depth, deep, shallow, seam, adapter, leverage, locality.

**절대 대체하지 말 것:** component, service, unit(module 대신) · API, signature(interface 대신) · boundary(seam 대신) · layer, wrapper(module을 의미할 때 module 대신).

**스타일에 맞는 phrasing:**

- "Order intake module is shallow — interface nearly matches the implementation."
- "Pricing leaks across the seam."
- "Deepen: one interface, one place to test."
- "Two adapters justify the seam: HTTP in prod, in-memory in tests."

**Wins bullet**은 용어집의 gain을 이름 붙입니다: *"locality: bugs concentrate in one module"*, *"leverage: one interface, N call sites"*, *"interface shrinks; implementation absorbs the wrappers"*. *"easier to maintain"*나 *"cleaner code"*라고 쓰지 마십시오. 이 용어는 용어집에 없고 자리를 얻지 못합니다.

망설임, throat-clearing, "it's worth noting that…" 금지. 문장이 bullet이 될 수 있으면 bullet로 만듭니다. bullet을 자를 수 있으면 자릅니다. 용어가 [LANGUAGE.md](LANGUAGE.md)에 없다면 새로 만들기 전에 있는 용어를 찾으십시오.
