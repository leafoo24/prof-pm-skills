# Stage 4: Gherkin Behavioral Spec Rules & Template

## Rules

1. **Given-When-Then format.** Group scenarios under `Feature:` blocks.
2. **Error branch coverage is mandatory.** Every error branch in Stage 2 (`%% --- 异常分支 ---` section) must have at least one corresponding Gherkin `Scenario`.
3. **UI feedback must be explicit** in every `Then` clause:
   - Toast messages: write the **exact text** (e.g., `Toast "无权访问所选知识库文件，请重新选择"`)
   - Button state: write `Button "[label]" 变为可用` or `Button "[label]" 禁用`
   - Visual state: write `[component] 显示 [state] 状态`
4. **API path in `When`**: if a step triggers a backend call, write it as `API 请求 METHOD /path/to/endpoint 被发出`. Paths must appear in Stage 2.
5. **Field values in `Given`/`When`**: use Stage 1 field names and enum values verbatim. Example: `status = "pending_review"`, not `status = "waiting"`.
6. **`Background:`** block per Feature for shared preconditions (e.g., logged-in user, seeded data).
7. **Scenario naming**: be concrete — include the triggering condition. Bad: `Scenario: Upload fails`. Good: `Scenario: 上传不支持格式的文件被前端拦截`.
8. **Do not write scenarios for happy paths only.** The happy path may be covered, but the bulk of scenarios should be edge cases and error branches.

## Required Sections in the Output File

```markdown
# 04 Gherkin Behavioral Spec

> API paths reference `02-sequence-diagram.md`.
> Field names and enum values reference `01-data-schema.md`.

---

## Feature: [Feature Name]

```gherkin
Feature: [Feature Name]

  Background:
    Given [shared precondition 1]
    And [shared precondition 2]

  Scenario: [Happy path — brief]
    Given [initial state using Stage 1 field names]
    When [user action / Button click]
    Then [API request is sent to /path from Stage 2]
    And [UI feedback: component state / Toast text]

  Scenario: [Error branch from Stage 2 — specific]
    Given [precondition that leads to this error]
    When [triggering action]
    Then [exact Toast text]
    And [button state]
    And [any additional UI effect]
```

---

## Feature: [Next Feature]
...

---

## Alignment Matrix

| Dimension | Check | Pass? |
|---|---|---|
| Data → Flow | Every payload field in Stage 2 is defined in Stage 1 | ✅ |
| Flow → Structure | Every Click in Stage 2 has a Button in Stage 3 | ✅ |
| Structure → Behavior | Every Error State in Stage 3 has a Gherkin trigger here | ✅ |
```

## Error Branch → Scenario Mapping

After writing all scenarios, fill this table to prove coverage:

| Stage 2 error branch | Feature | Scenario title |
|---|---|---|
| `403 FORBIDDEN` in Flow A | Feature: X | `Scenario: 无权访问他人私有文件` |
| `503 SERVICE_UNAVAILABLE` in Flow A | Feature: X | `Scenario: LLM 服务不可用时的降级提示` |
| … | … | … |

Include this table in the output file.

## Common Mistakes to Avoid

- Writing `Then the error is shown` — always specify the exact Toast text.
- Using field values not defined in Stage 1 enums (e.g., `status = "waiting"` when Stage 1 says `pending`).
- Referencing an API path that does not appear in Stage 2.
- Covering only the happy path — each Feature should have more error scenarios than success scenarios.
- Forgetting the Alignment Matrix table at the end of the file.
