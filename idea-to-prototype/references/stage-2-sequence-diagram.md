# Stage 2: Sequence Diagram Rules & Template

## Rules

1. **Mermaid `sequenceDiagram` syntax** inside a fenced ` ```mermaid ` block.
2. **Payload field names must match Stage 1 exactly.** Copy field names from `01-data-schema.md` verbatim — no aliases, no paraphrasing.
3. **Every flow must contain:**
   - 1 success path (happy path)
   - At least 2 error branches (typical: 403 permission error, 500/503 server error, plus one domain-specific error such as validation or empty result)
4. **Use `%% --- label ---` comments** to visually separate the success path from error branches within the same diagram.
5. **Participant naming**: use short, descriptive labels (e.g., `FE as 前端`, `API as 后端 API`).
6. **Return arrow**: use `-->>` for responses. Use `->>` for requests.
7. **Error response format**: `API-->>FE: 4xx/5xx {code: "SNAKE_CASE_CODE", message: "..."}` — the `code` field becomes the canonical error token referenced in Stage 4 Gherkin.
8. **One diagram per major flow.** Split large systems into multiple `sequenceDiagram` blocks, each with a `### Flow Name` heading.

## Required Sections in the Output File

```markdown
# 02 Sequence Diagrams

> Payload field names are sourced from `01-data-schema.md`. Error `code` values are canonical tokens for Stage 4.

---

### Flow A: [Flow Name]（主流程 + 异常分支）

```mermaid
sequenceDiagram
    actor User as 用户
    participant FE as 前端
    participant API as 后端 API
    participant SVC as 外部服务

    %% --- 成功路径 ---
    User->>FE: [action]
    FE->>API: METHOD /path {field1, field2}
    API->>SVC: [internal call]
    SVC-->>API: [result]
    API-->>FE: 200 {responseField}
    FE->>User: [UI update]

    %% --- 异常分支 1：403 权限不足 ---
    User->>FE: [unauthorized action]
    FE->>API: METHOD /path
    API-->>FE: 403 {code: "FORBIDDEN", message: "..."}
    FE->>User: Toast "..."

    %% --- 异常分支 2：500 服务错误 ---
    API->>SVC: [call]
    SVC-->>API: 500 ServiceError
    API-->>FE: 503 {code: "SERVICE_UNAVAILABLE", message: "..."}
    FE->>User: Toast "..."
```

---

### Flow B: [Next Flow]
...
```

## Error Branch Checklist

Before finishing this stage, confirm each flow covers at least these branch types (where applicable):

| Branch Type | HTTP Code | `code` pattern |
|---|---|---|
| Permission denied | 403 | `FORBIDDEN` |
| Resource not found | 404 | `NOT_FOUND` |
| Validation failure | 422 | `VALIDATION_ERROR` |
| External service down | 503 | `SERVICE_UNAVAILABLE` |
| Empty / no results | 200 | _(handled inline, not as error)_ |

## Common Mistakes to Avoid

- Using field names not defined in Stage 1 (creates a data↔flow misalignment).
- Showing only the happy path and omitting error branches.
- Writing `API-->>FE: error` without a structured `{code, message}` — Stage 4 needs the `code` token.
- Deeply nesting `alt` / `opt` blocks — prefer separate `%% --- branch ---` comment sections for readability.
