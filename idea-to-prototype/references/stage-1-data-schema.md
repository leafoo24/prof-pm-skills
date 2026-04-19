# Stage 1: Data Schema Rules & Template

## Rules

1. **One JSON block per entity.** Use a fenced code block with `json` language tag.
2. **Every field must declare**: name, type, and — where the set of values is bounded — an inline enum comment.
3. **`status` field is mandatory** on every entity. Name the enum values explicitly (do not write `string`).
4. **Foreign keys**: write `"FK → EntityName.id"` in the type comment.
5. **Timestamps**: use `"ISO8601"` as the type. Use `"ISO8601 | null"` for optional timestamps.
6. **Nullable fields**: append `" | null"` to the type.
7. **Array of primitives**: `"string[]"`.  Array of objects: inline the object shape or reference another entity.
8. **No placeholder values**: every enum value must be a real business term, not `value1 / value2`.

## Required Sections in the Output File

```markdown
# 01 Data Schema

> [one-line summary of what this system manages]
> All field names defined here are canonical — Stages 2-4 must use them verbatim.

---

## EntityName（中文说明）

```json
{
  "id": "string (UUID)",
  "fieldName": "type  // enum: val_a | val_b | val_c",
  "status": "enum: pending | active | archived | failed"
}
```

---

## [next entity...]
```

## Minimal Entity Template

```json
{
  "id": "string (UUID)",
  "name": "string",
  "status": "enum: pending | active | archived | failed",
  "createdAt": "ISO8601",
  "updatedAt": "ISO8601"
}
```

## Status Naming Conventions

Pick from these standard names; introduce custom values only when the above don't fit:

| Lifecycle | Typical enum values |
|---|---|
| Workflow | `draft → submitted → reviewing → approved → rejected` |
| Processing | `pending → processing → indexed → failed` |
| Visibility | `active → archived → withdrawn` |
| Access | `active → revoked` |

## Common Mistakes to Avoid

- Writing `"status": "string"` — always name the enum values.
- Defining a relationship field as bare `"string"` — always add `(FK → ...)`.
- Using camelCase inconsistently — pick one convention and apply it to all entities.
- Omitting `updatedAt` on mutable entities.
