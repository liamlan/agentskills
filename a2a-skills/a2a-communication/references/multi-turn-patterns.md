# Multi-Turn Patterns

Common patterns for multi-turn subagent interactions. Read this when your
skill involves conditional logic, dependent fields, or sequential collection.

---

## Pattern 1: Linear collection

The simplest case — subagent asks for fields one at a time because each answer
informs the next question.

```
Turn 1: orchestrator → subagent (initial context)
Turn 2: subagent     → INPUT_REQUIRED { field: "account_type" }
Turn 3: orchestrator → input_response { field: "account_type", value: "BUSINESS" }
Turn 4: subagent     → INPUT_REQUIRED { field: "registration_number" }
Turn 5: orchestrator → input_response { field: "registration_number", value: "BRN-001" }
Turn 6: subagent     → COMPLETED
```

Each `INPUT_REQUIRED` is a deliberate pause. The subagent uses the prior answer
to determine what to ask next. This is the right pattern when later questions
depend on earlier answers.

---

## Pattern 2: Upfront collection

Subagent knows all required fields from the start and asks for everything at once.
Reduces round trips. Use this when fields are independent of each other.

Single `INPUT_REQUIRED` turn with multiple `input_request` DataParts — but
remember each DataPart carries exactly one `input_request`. Multiple fields
means multiple parts:

```json
{
  "parts": [
    {
      "text": "We need a couple more details.",
      "mediaType": "text/plain"
    },
    {
      "data": {
        "context": { ... },
        "input_request": {
          "field": "preferred_name",
          "constraints": { "type": "string" }
        }
      },
      "mediaType": "application/json"
    },
    {
      "data": {
        "context": { ... },
        "input_request": {
          "field": "contact_number",
          "constraints": { "type": "string", "pattern": "phone" }
        }
      },
      "mediaType": "application/json"
    }
  ]
}
```

The orchestrator collects all fields and sends them back together in one
`input_response` array:

```json
{
  "data": {
    "input_response": [
      { "field": "preferred_name",  "value": "John" },
      { "field": "contact_number",  "value": "+1-555-0100" }
    ]
  }
}
```

Note: `input_response` is an array when returning multiple fields,
a single object when returning one.

---

## Pattern 3: Dependency chain (orchestrator-side)

When one field's valid values depend on another, the orchestrator handles
the chain — the subagent does not need to know about it. The subagent just
asks for `account_type` and receives it. The orchestrator resolved
`selected_account → account_type` silently before the first message was sent.

This is managed by the orchestrator's field registry. See the registry
documentation for dependency chain design. From the subagent's perspective,
context fields just appear — it does not need to ask for them.

---

## Pattern 4: Conditional fields

Subagent asks for a field only if a condition is met. Implement this with
standard branching in your `execute` method — there is no special A2A
primitive for conditionals.

```
if account_type == "BUSINESS":
  ask for registration_number
else:
  skip directly to completion
```

The subagent transitions to `INPUT_REQUIRED` only for the conditional field.
If the condition is not met, it continues to `COMPLETED` without asking.

---

## Pattern 5: Retry on invalid input

If a user submits invalid data that passes orchestrator validation but fails
your business rules, return another `INPUT_REQUIRED` with a descriptive
`context.error` field so the orchestrator can surface it:

```json
{
  "data": {
    "context": {
      "error": "That registration number is already associated with another account.",
      "previous_value": "BRN-001"
    },
    "input_request": {
      "field": "business_registration_number",
      "label": "Business Registration Number",
      "constraints": {
        "type": "string",
        "pattern": "BRN-[0-9]{6}"
      }
    }
  }
}
```

The orchestrator renders the error message alongside the form.

---

## Loop termination

Always guard against infinite `INPUT_REQUIRED` loops. The orchestrator enforces
a max-turn limit — but your subagent should also track how many times it has
asked for the same field and fail gracefully rather than looping forever:

```
if attempts["business_registration_number"] > 3:
  transition to FAILED with reason "max_input_attempts_exceeded"
```
