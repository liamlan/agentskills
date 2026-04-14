---
name: a2a-orchestrator
description: >
  Use this skill whenever a teammate needs to implement the orchestrator side of
  an A2A agent system. Triggers when someone asks how to build an orchestrator,
  route agent responses, implement a field registry, resolve data before calling
  a subagent, generate low-code forms from INPUT_REQUIRED responses, handle
  dependency chains between fields, dispatch resolvers (API, function, MCP),
  detect user intent, or manage multi-turn task state. Also use when someone asks
  about pre-fetching, intent classification, component selection (radio vs dropdown
  vs free text), or the main orchestrator loop.
---

# A2A Orchestrator Skill

This skill guides you through building the orchestrator that sits between the
user (upstream chat service) and your A2A subagents. The orchestrator's job is
to resolve data intelligently — silently where possible, via user input only
when necessary.

If you are building a **subagent** instead, see the `a2a-communication` skill.

---

## Quick orientation

The orchestrator has six components. You will likely need all of them:

| Component | What it does |
|---|---|
| Intent Classifier | Detects which skill to invoke from user message |
| Intent-to-Fields Map | Pre-fetches known fields before subagent is called |
| Field Registry | Declares how every field is resolved (session / API / MCP / user) |
| Resolver Dispatcher | Routes resolver calls to function, API, or MCP implementations |
| Dependency Graph Resolver | Executes fields in dependency order, batches silent fetches |
| Low-Code Generator | Converts `input_request` constraints into upstream form components |

The flow is:

```
User message
     │
     ▼
Intent Classifier → skill ID
     │
     ▼
Intent-to-Fields Map → pre-fetch known fields silently
     │
     ▼
message/send to subagent (with pre-fetched context)
     │
     ├── TASK_STATE_INPUT_REQUIRED
     │        │
     │        ▼
     │   Field Registry lookup
     │        ├── source: session/fetch → resolve silently → send back
     │        └── source: user → Low-Code Generator → upstream form → validate → send back
     │
     └── TASK_STATE_COMPLETED → surface result to user
```

---

## Component 1: Intent Classifier

Classifies the user's message into a known skill ID. Use a constrained LLM
call — never freeform output.

```typescript
async function classifyIntent(userMessage: string): Promise<IntentResult> {
  const response = await llm.complete({
    system: `Classify the user intent into one of these skill IDs:
      - change_account_type
      - change_email
      - cancel_subscription
      Return JSON only: { "skillId": "<id>", "confidence": 0.0-1.0 }
      If no match: { "skillId": null }`,
    user: userMessage
  })
  return JSON.parse(response)
}
```

If `confidence` is below 0.7, ask the user to clarify rather than proceeding.

---

## Component 2: Intent-to-Fields Map

Performance optimization — pre-fetches fields the orchestrator knows will be
needed before the subagent ever asks. Reduces `INPUT_REQUIRED` round trips.

```typescript
const intentFieldMap: Record<string, string[]> = {
  change_account_type: ["account_number", "full_name", "current_account_type"],
  change_email:        ["account_number", "full_name", "current_email"],
  cancel_subscription: ["account_number", "plan_tier", "subscription_id"]
}
```

Fields not in the map are still handled at `INPUT_REQUIRED` time via the
registry. The map is an optimization, not the only resolution path.

---

## Component 3: Field Registry

The single source of truth for how to resolve any field. Completely decoupled
from subagents — subagents declare *what* they need, the registry decides *how*
to get it.

```typescript
const fieldRegistry: Record<string, FieldDefinition> = {

  account_number: {
    source: "session",
    resolver: { type: "function", target: "session.getAccountNumber", returns: "value" }
  },

  current_account_type: {
    source: "fetch",
    resolver: {
      type: "api",
      target: "accountService.getAccountType",
      params: { accountId: "{{account_number}}" },
      returns: "value"
    },
    dependsOn: ["account_number"]
  },

  available_plans: {
    source: "fetch",
    resolver: {
      type: "mcp",
      server: "billing-mcp-server",
      tool: "get_available_plans",
      params: { accountType: "{{account_type}}", region: "{{session.region}}" },
      returns: "options"
    },
    dependsOn: ["account_type"],
    fallback: {
      type: "api",
      target: "billingService.getPlans",
      params: { accountType: "{{account_type}}" },
      returns: "options"
    },
    retries: 2,
    timeoutMs: 3000
  },

  new_email: {
    source: "user"
    // No resolver — constraints come from the subagent's input_request
  }
}
```

`{{field_name}}` tokens in params are replaced with resolved session values
at dispatch time.

**Source types:**
- `session` — already in memory, no fetch needed
- `fetch` — resolved silently via API or MCP, user never sees it
- `user` — must be collected via upstream UI

---

## Component 4: Resolver Dispatcher

Routes calls to the correct resolver. All resolver types share the same
interface — the rest of the orchestrator never needs to know which is running.

See `references/resolver-dispatcher.md` for full implementation including
MCP client pooling, retry logic, timeout handling, and fallback chaining.

---

## Component 5: Dependency Graph Resolver

Executes fields in topological order. Fields with no unmet dependencies
resolve first; user-facing fields become natural blocking points.

Key rules:
- Validate the graph for cycles **at startup**, not at runtime
- Batch consecutive silent fetches between user-input steps
- A field cannot be resolved until all its `dependsOn` fields are satisfied

See `references/dependency-resolver.md` for full implementation including
topological sort and cycle detection.

---

## Component 6: Low-Code Generator

Converts the subagent's `input_request` constraints into a component
definition for the upstream chat service.

### Component selection

| `type`    | Condition              | Component           |
|-----------|------------------------|---------------------|
| `boolean` | —                      | Radio (Yes / No)    |
| `enum`    | ≤ 4 values             | Radio               |
| `enum`    | 5–10 values            | Dropdown            |
| `enum`    | > 10 values            | Searchable dropdown |
| `string`  | pattern present        | Validated free text |
| `string`  | no pattern             | Free text           |
| `integer` | min/max present        | Numeric with bounds |
| `date`    | —                      | Date picker         |

Always validate user input against the original constraints before sending
back to the subagent. The subagent trusts what it receives is already valid.

See `references/low-code-generator.md` for full implementation including
validation logic and error re-rendering.

---

## The Main Loop

```typescript
async function handleUserMessage(userMessage: string, session: SessionContext) {
  // 1. Detect intent
  const { skillId, confidence } = await classifyIntent(userMessage)
  if (!skillId || confidence < 0.7) return askUserToClarify()

  // 2. Pre-fetch known fields
  const fieldsToFetch = intentFieldMap[skillId] ?? []
  await dependencyResolver.resolveAll(fieldsToFetch, session)

  // 3. Send to subagent
  const task = await a2aClient.sendMessage({
    contextId: session.contextId,
    role: "ROLE_USER",
    parts: [
      { text: userMessage, mediaType: "text/plain" },
      { data: { context: session.getResolved() }, mediaType: "application/json" }
    ]
  })

  return handleTaskState(task, session)
}

async function handleTaskState(task: A2ATask, session: SessionContext) {
  switch (task.status.state) {

    case "TASK_STATE_INPUT_REQUIRED": {
      const parts = task.status.message.parts
      const textPart = parts.find(p => "text" in p)
      const dataPart = parts.find(p => "data" in p)

      if (textPart) chatUI.appendMessage(textPart.text)
      if (dataPart?.data.context) session.merge(dataPart.data.context)

      const inputRequest = dataPart?.data.input_request
      if (!inputRequest) break

      // Try registry first — resolve silently if possible
      const fieldDef = fieldRegistry[inputRequest.field]
      if (fieldDef?.source !== "user") {
        const result = await dispatcher.resolve(fieldDef, session)
        session.set(inputRequest.field, result.value)
        return sendInputResponse(inputRequest.field, result.value, session)
      }

      // Needs user input — generate form
      const lowCode = selectComponent(inputRequest.constraints)
      const userValue = await upstream.renderForm({
        ...lowCode,
        label: inputRequest.label,
        binding: inputRequest.field
      })

      const validation = validate(inputRequest, userValue)
      if (!validation.valid) {
        chatUI.appendError(validation.reason)
        return handleTaskState(task, session)
      }

      return sendInputResponse(inputRequest.field, userValue, session)
    }

    case "TASK_STATE_COMPLETED":
      chatUI.appendResult(task.artifacts?.[0]?.parts?.[0]?.data?.result)
      break

    case "TASK_STATE_FAILED":
      chatUI.appendError(task.status.message?.parts?.[0]?.text ?? "Something went wrong")
      break
  }
}

async function sendInputResponse(field: string, value: any, session: SessionContext) {
  const task = await a2aClient.sendMessage({
    contextId: session.contextId,
    role: "ROLE_USER",
    parts: [{
      data: { input_response: { field, value } },
      mediaType: "application/json"
    }]
  })
  return handleTaskState(task, session)
}
```

---

## Reference files

- `references/resolver-dispatcher.md` — Full dispatcher, MCP client pool, retry + fallback
- `references/dependency-resolver.md` — Topological sort, cycle detection, batching
- `references/low-code-generator.md` — Component selection, validation, error handling
