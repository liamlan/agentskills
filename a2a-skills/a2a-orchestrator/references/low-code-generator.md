# Low-Code Generator

Converts `input_request` constraints from the subagent into component definitions
for the upstream chat service, and validates user input before sending it back.

---

## Component selection

```typescript
function selectComponent(constraints: FieldConstraints): LowCodeComponent {
  switch (constraints.type) {

    case "boolean":
      return {
        component: "radio",
        options: [
          { value: "true",  label: "Yes" },
          { value: "false", label: "No" }
        ]
      }

    case "enum": {
      const count = constraints.values.length
      const base = { options: constraints.values }
      if (count <= 4)  return { component: "radio",              ...base }
      if (count <= 10) return { component: "dropdown",           ...base }
      return               { component: "searchable-dropdown",   ...base }
    }

    case "string":
      return {
        component: "freetext",
        placeholder: constraints.placeholder,
        maxLength: constraints.maxLength,
        validation: constraints.pattern ? {
          pattern: constraints.pattern,
          errorMessage: `Must match format: ${constraints.pattern}`
        } : undefined
      }

    case "integer":
      return {
        component: "numeric",
        min: constraints.min,
        max: constraints.max
      }

    case "date":
      return {
        component: "datepicker",
        min: constraints.min,
        max: constraints.max
      }

    default:
      return { component: "freetext" }
  }
}
```

---

## Building the full low-code payload

```typescript
function buildLowCode(inputRequest: InputRequest): LowCodePayload {
  const component = selectComponent(inputRequest.constraints)

  return {
    ...component,
    label:   inputRequest.label,
    binding: inputRequest.field,
    error:   inputRequest.context?.error ?? undefined  // surface subagent retry errors
  }
}
```

---

## Validation

Always validate before sending back to the subagent. The subagent trusts that
what it receives already satisfies the declared constraints.

```typescript
function validate(request: InputRequest, value: any): ValidationResult {
  const { constraints } = request

  if (value === null || value === undefined || value === "") {
    return { valid: false, reason: `${request.label} is required` }
  }

  if (constraints.type === "enum") {
    const valid = constraints.values.map(v => v.value)
    if (!valid.includes(value)) {
      return { valid: false, reason: "Please select one of the available options" }
    }
  }

  if (constraints.type === "string" && constraints.pattern) {
    if (!new RegExp(constraints.pattern).test(value)) {
      return {
        valid: false,
        reason: constraints.patternError ?? `Must match format: ${constraints.pattern}`
      }
    }
  }

  if (constraints.type === "integer") {
    const num = Number(value)
    if (isNaN(num) || !Number.isInteger(num)) {
      return { valid: false, reason: "Must be a whole number" }
    }
    if (constraints.min !== undefined && num < constraints.min) {
      return { valid: false, reason: `Minimum value is ${constraints.min}` }
    }
    if (constraints.max !== undefined && num > constraints.max) {
      return { valid: false, reason: `Maximum value is ${constraints.max}` }
    }
  }

  return { valid: true }
}
```

---

## Processing an INPUT_REQUIRED turn

```typescript
async function processInputRequired(
  dataPart: DataPart,
  session: SessionContext
): Promise<void> {
  const { context, input_request } = dataPart.data

  // Absorb context into session
  if (context) session.merge(context)

  // Try registry first
  const fieldDef = fieldRegistry[input_request.field]
  if (fieldDef && fieldDef.source !== "user") {
    const result = await dispatcher.resolve(fieldDef, session)
    session.set(input_request.field, result.value)
    await sendInputResponse(input_request.field, result.value, session)
    return
  }

  // Render form and collect from user
  let userValue: any
  let attempts = 0

  while (true) {
    const lowCode = buildLowCode(input_request)
    userValue = await upstream.renderForm(lowCode)

    const validation = validate(input_request, userValue)
    if (validation.valid) break

    attempts++
    if (attempts >= 3) {
      // Give up after 3 client-side validation failures
      await a2aClient.cancelTask(session.taskId)
      chatUI.appendError("Unable to collect valid input. Please try again.")
      return
    }

    // Re-render with error
    chatUI.appendError(validation.reason)
  }

  await sendInputResponse(input_request.field, userValue, session)
}
```

---

## String pattern shortcuts

These pattern values are recognized by the upstream renderer and trigger
specialized keyboard/input modes:

| Pattern string | Renders as |
|---|---|
| `"email"` | Email input (email keyboard on mobile) |
| `"phone"` | Phone input (numeric keyboard) |
| `"url"` | URL input |

Use these as the `pattern` value in `constraints` when the subagent knows
the expected format is one of these common types.
