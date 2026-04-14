# Field Constraints

Full schema for the `constraints` block inside `input_request`.
The orchestrator uses this to select the right UI component and validate
user input before sending it back.

---

## Enum

Use when the valid values are a known, finite set. The subagent is responsible
for determining eligibility — only return values the user is actually allowed
to select.

```json
{
  "type": "enum",
  "values": [
    { "value": "SAVINGS",  "label": "Savings Account" },
    { "value": "BUSINESS", "label": "Business Account" }
  ]
}
```

**Orchestrator renders:**
- ≤ 4 values → radio buttons
- 5–10 values → dropdown
- > 10 values → searchable dropdown

---

## String

Use for freeform text input. Include `pattern` when there is a known format
the orchestrator should validate before sending back.

```json
{
  "type": "string",
  "pattern": "BRN-[0-9]{6}",
  "placeholder": "e.g. BRN-123456",
  "maxLength": 50
}
```

**Fields:**
- `pattern` — regex the value must match (optional)
- `placeholder` — hint text shown in the input (optional)
- `maxLength` — character limit (optional)

**Orchestrator renders:** free text input with inline validation if `pattern` present.

**Pattern shortcuts** — these are recognized by the orchestrator and trigger
specialized inputs (email keyboard on mobile, etc.):
- `"email"` — email address
- `"phone"` — phone number
- `"url"` — web URL

---

## Boolean

Use for yes/no decisions.

```json
{
  "type": "boolean"
}
```

**Orchestrator renders:** radio buttons — Yes / No.

---

## Integer

Use for whole number input. Include bounds when the valid range is known.

```json
{
  "type": "integer",
  "min": 1,
  "max": 28
}
```

**Orchestrator renders:**
- With `min`/`max` → numeric input with bounds enforced
- Without bounds → plain numeric input

---

## Date

Use when you need a calendar date. Bounds are ISO 8601 date strings.

```json
{
  "type": "date",
  "min": "2026-01-01",
  "max": "2026-12-31"
}
```

**Orchestrator renders:** date picker.

---

## Validation before sending back

The orchestrator validates user input against the declared constraints before
calling `message/send`. Your subagent can therefore trust that:
- Enum values are always from the declared `values` list
- String values match `pattern` if declared
- Integer values are within `min`/`max` if declared

Do not re-validate constraints in your subagent — use the received value directly.
Only validate business rules that go beyond the declared constraints (e.g.
"BUSINESS accounts cannot be downgraded to SAVINGS").
