# Stage 3: Site Map Rules & Template

## Rules

1. **Tree Markdown format.** Use `├──` / `└──` / `│` indentation. Each node is one line.
2. **Coverage requirement.** Scan Stage 2 for every line matching `User ->> FE` or `User->>FE`. Each of those interactions must correspond to a page, panel, or Button/component in the tree.
3. **State annotation is mandatory** on every interactive component and every list/detail page. Use the format `(StateA / StateB / StateC)`. Standard states:
   - `Loading` — async fetch in progress
   - `Empty` — fetch succeeded, zero results
   - `List` — fetch succeeded, one or more results
   - `Error` — fetch failed or permission denied
   - `Idle` — input/form waiting for user
   - `Submitting` — form submit in progress
4. **Group by screen / module**, not by data entity.
5. **Mark deferred features** with `[Phase 2]` so they are visible but clearly out of scope.
6. **Buttons must be named.** Write `Button: [label]` for every interactive control that appears in Stage 2. Do not write generic "actions".
7. **Modals and drawers** are child nodes of the page that opens them.

## Required Sections in the Output File

```markdown
# 03 Site Map

> Every `User->>FE` interaction in `02-sequence-diagram.md` has a matching component below.
> State annotations follow the `(State / State)` convention.

---

AppName
├── Page / Module A (Loading / Empty / List)
│   ├── Sub-panel or Tab (Loading / Error)
│   │   ├── ItemCard (Default / Selected)
│   │   └── Button: [Action Label]
│   ├── DetailPage (Loading / Preview / Error)
│   │   ├── Button: [Action 1]
│   │   └── Button: [Action 2]
│   └── SearchBar (Idle / Loading / Empty / ResultList)
│
├── Page / Module B
│   ├── ...
│   └── [Phase 2] FeatureName
│
└── Admin Section [role: admin only]
    └── ...
```

## Mapping Checklist

After writing the tree, scan Stage 2 and check each item:

| Stage 2 interaction | Mapped to (Stage 3 node) |
|---|---|
| `User->>FE: 选择知识库范围` | `KnowledgeScopeSelector` |
| `User->>FE: 点击"发送"` | `Button: 发送` under `DialoguePage` |
| … | … |

Include this table at the bottom of `spec/03-site-map.md` as evidence of coverage.

## Common Mistakes to Avoid

- Writing a page without state annotations — every page/list must show its empty and error states.
- Omitting a Button that appears in Stage 2 — the Flow→Structure alignment check will catch this.
- Listing data entities as pages (e.g., a page called "KnowledgeFile") — pages are user experiences, not data tables.
- Nesting deeper than 4 levels — flatten by moving sub-panels to separate named sections.
