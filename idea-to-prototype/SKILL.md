---
name: prd-to-prototype
description: Generate a complete 5-stage product specification + React prototype from a business requirements document. Pipeline: [Data Schema → Sequence Diagram → Site Map → Gherkin → React Prototype]. Each stage writes its own file. Use when the user provides a business requirements document and asks for a spec, system design, prototype, or says "按ai_spec生成", "写规格文档", "生成原型", "generate spec", "generate prototype". Enforces SSOT, zero hallucination, and dependency-inversion between layers.
---

# PRD to Prototype

Generate a complete system specification and interactive prototype from a business requirements document. Write each stage to its own file in order — later stages depend on earlier ones.

## Output Files

| Stage | File | Format |
|---|---|---|
| 1 | `spec/01-data-schema.md` | JSON entities |
| 2 | `spec/02-sequence-diagram.md` | Mermaid sequenceDiagram |
| 3 | `spec/03-site-map.md` | Tree Markdown |
| 4 | `spec/04-gherkin-spec.md` | Given-When-Then |
| 5 | `prototype/` | Vite + React 18 + Ant Design 5 |

Place `spec/` and `prototype/` adjacent to the business requirements file unless the user specifies otherwise.

## Workflow

Run stages **strictly in order**. Each stage must be complete and written to its file before starting the next.

### Stage 1 → `spec/01-data-schema.md`

Define all data entities. Read `references/stage-1-data-schema.md` for rules and template.

Key constraints:
- JSON format, one code block per entity
- Every entity MUST have a `status` field with named enum values
- All field names defined here are the canonical names used everywhere else

### Stage 2 → `spec/02-sequence-diagram.md`

Define all business flows. Read `references/stage-2-sequence-diagram.md` for rules and template.

Key constraints:
- Mermaid `sequenceDiagram` syntax
- Message payload parameter names MUST match Stage 1 field names exactly
- Each flow: 1 success path + at least 2 error branches (e.g., 403, 500, validation)

### Stage 3 → `spec/03-site-map.md`

Define the page/component structure. Read `references/stage-3-site-map.md` for rules and template.

Key constraints:
- Tree Markdown
- Every `User ->> Frontend` interaction in Stage 2 MUST have a corresponding page or component
- Every leaf node annotates its state variants: `(Empty / Loading / List / Error)`

### Stage 4 → `spec/04-gherkin-spec.md`

Define behavioral scenarios. Read `references/stage-4-gherkin-spec.md` for rules and template.

Key constraints:
- Given-When-Then format, grouped by Feature
- MUST cover every error branch defined in Stage 2
- Each scenario MUST specify the exact UI feedback: Toast text, button enable/disable state

### Stage 5 → `prototype/`

Generate a runnable interactive prototype. Read `references/stage-5-prototype.md` for rules and template.

Key constraints:
- Vite + React 18 + Ant Design 5; install ONLY packages actually used
- MUST verify every `@ant-design/icons` icon name exists before writing `import` — do not assume
- All mock data MUST be generic/desensitized — no real company names, real employee names, or sensitive identifiers
- Every page in Stage 3 MUST have a corresponding `.jsx` component

## Alignment Matrix Self-Check

After writing all four spec files, verify these three checks and append the result table to `spec/04-gherkin-spec.md`:

| Dimension | Check | Pass? |
|---|---|---|
| Data → Flow | Every payload field in Stage 2 is defined in Stage 1 | ✅ / ❌ |
| Flow → Structure | Every Click/Button in Stage 2 has a component in Stage 3 | ✅ / ❌ |
| Structure → Behavior | Every Error State in Stage 3 has a Gherkin trigger in Stage 4 | ✅ / ❌ |

If any check fails, fix the gap before proceeding to Stage 5.

## Modification Mode

When the user asks to change an **existing** spec or prototype (not generate from scratch), follow this protocol instead of the full 5-stage pipeline.

### Step 1 — Classify the change

Before touching any file, decide which layer the change lives in:

| Layer | Examples | Files affected |
|---|---|---|
| **UI-only** | Delete a button, change label text, adjust layout, reorder columns | `prototype/` only |
| **Feature-level** | Remove a whole page/tab, add a new flow, rename a feature | `spec/03-site-map.md`, `spec/04-gherkin-spec.md`, `prototype/` |
| **Data-level** | Add/remove an entity field, rename a status enum value, change a relationship | All four `spec/` files + `prototype/` |

If unsure which layer, choose the **higher** one (safer to do more).

### Step 2 — Apply changes in dependency order

- **UI-only**: edit `prototype/` directly.
- **Feature-level**: update spec files first (`03` → `04`), then `prototype/`.
- **Data-level**: update spec files first (`01` → `02` → `03` → `04`), then `prototype/`.

Never edit `prototype/` before the spec files are consistent.

### Step 3 — Report what changed

End every modification response with a one-line status for each affected file:

```
修改范围：
- spec/03-site-map.md   ✅ 已更新（删除「收藏」节点）
- spec/04-gherkin-spec.md ✅ 已更新（删除收藏相关场景）
- prototype/            ✅ 已更新（移除 StarOutlined 按钮及收藏逻辑）
- spec/01、02           ⏭ 未涉及（数据结构未变）
```

This makes it clear to the user which files are in sync and which were intentionally skipped.

---

## Hard Rules

- **Zero hallucination**: No `lorem ipsum`, `// TODO`, or undefined placeholders anywhere.
- **No improvisation**: If the business document does not define a behavior, STOP and ask the user — do not invent it.
- **All API paths** in Gherkin `When` steps must appear as messages in Stage 2 diagrams.
- **Modification protocol**: When requirements change → update Stage 1 first → propagate forward through stages → never edit code directly.
- **Icon safety**: Before using any icon from `@ant-design/icons`, verify the exact export name exists. Run `ls node_modules/@ant-design/icons/lib/icons | grep <Name>` before writing the import. An unresolved icon causes a blank page at runtime with no visible error.
- **Minimal bundle**: Only install packages you will actually reference in code. Prefer Ant Design's built-in components over adding extra libraries. Avoid `import 'antd'` — import individual components (`import { Button } from 'antd'`). Total production JS should stay under 500 KB gzipped.
- **Desensitized mock data**: Replace all real organization names, real personal names, and project names with generic placeholders (e.g., "某电力公司" → "XX能源集团", real names → fictional names). Never include data that could identify a real organization or individual.
