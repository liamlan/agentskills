---
name: a2a-communication
description: >
  Use this skill whenever a teammate needs to implement agent-to-agent communication
  following the A2A v1.0 standard. Triggers when someone asks how to build a subagent,
  implement A2A, create a skill that communicates via A2A, handle multi-turn agent
  conversations, pass data between agents, collect user input from a subagent, or
  design an orchestrator-subagent flow. Also use when someone asks about INPUT_REQUIRED,
  DataPart, contextId, task lifecycle, or low-code form generation from agent responses.
---

# A2A Communication Skill

This skill guides you through implementing agent communication that follows the A2A v1.0
standard, including our custom extensions for low-code input collection. Use it whenever
you're building a subagent, orchestrator, or any component that speaks A2A.

---

## Quick orientation

There are two layers to our A2A implementation:

1. **Vanilla A2A v1.0** — the open standard. Covers task lifecycle, message structure,
   Parts, contextId threading. Any A2A-compliant orchestrator can consume this.

2. **Our custom extension** — sits on top of A2A. Covers the `input_request` /
   `input_response` DataPart contract that drives low-code form generation upstream.

If your subagent only needs the standard — stop at layer 1. If it needs to collect
input from users via forms, read layer 2 as well.

---

## Layer 1: Core A2A concepts

### Task lifecycle

Every interaction is a `Task`. Tasks move through these states:

```
TASK_STATE_SUBMITTED
TASK_STATE_WORKING
TASK_STATE_INPUT_REQUIRED   ← subagent needs more data
TASK_STATE_COMPLETED
TASK_STATE_FAILED
TASK_STATE_CANCELED
TASK_STATE_REJECTED
TASK_STATE_AUTH_REQUIRED
```

`TASK_STATE_INPUT_REQUIRED` is your primary signal that something is needed before
the task can continue. The orchestrator intercepts this state and acts on it.

### Message structure

Every message has a `role` and a `parts` array. Parts carry the actual content:

```json
{
  "role": "ROLE_AGENT",
  "parts": [
    { "text": "...",           "mediaType": "text/plain"       },
    { "data": { ... },         "mediaType": "application/json" },
    { "url":  "https://...",   "mediaType": "application/pdf"  }
  ]
}
```

Parts are typed by which key is present — `text`, `data`, or `url`. A single message
can carry multiple parts of different types simultaneously.

### contextId

`contextId` threads all turns of a conversation together. The orchestrator keeps it
stable for the entire interaction. The subagent uses it to reconstruct state.

```
Turn 1 message/send  → contextId: "ctx-456"
Turn 2 INPUT_REQUIRED ← contextId: "ctx-456"
Turn 3 message/send  → contextId: "ctx-456"   ← same, always
Turn 4 COMPLETED     ← contextId: "ctx-456"
```

Never generate a new contextId mid-task. If it is missing, the task has no thread.

### Sending a message

```
POST /v1/message:send
A2A-Version: 1.0
Content-Type: application/json

{
  "message": {
    "messageId": "<uuid>",
    "role": "ROLE_USER",
    "contextId": "<stable-id>",
    "parts": [ ... ]
  }
}
```

For real-time state updates, use `message/stream` (SSE) instead of polling
`tasks/get`. This is preferred when your upstream is a chat service.

---

## Layer 2: Our custom extension

### When to use it

Declare the low-code extension in your Agent Card skill only when your subagent
needs to collect input from a human via a UI. For non-UI upstreams, emit the same
`input_request` shape — the orchestrator will resolve it silently via the registry
rather than rendering a form.

### The input_request / input_response contract

When your subagent needs data it cannot resolve itself, it returns
`TASK_STATE_INPUT_REQUIRED` with this DataPart shape:

```json
{
  "data": {
    "context": {
      "current_account_type": "BASIC",
      "any_other_relevant_state": "..."
    },
    "input_request": {
      "field": "target_account_type",
      "label": "Select new account type",
      "constraints": {
        "type": "enum",
        "values": [
          { "value": "SAVINGS",  "label": "Savings Account" },
          { "value": "BUSINESS", "label": "Business Account" }
        ]
      }
    }
  },
  "mediaType": "application/json"
}
```

`context` and `input_request` live in the **same DataPart** — they belong to the
same turn and should not be separated.

### Constraint types

| `type`    | Extra fields                        | Renders as          |
|-----------|-------------------------------------|---------------------|
| `enum`    | `values: [{value, label}]`         | radio (≤4) / dropdown (>4) |
| `string`  | optional `pattern`, `placeholder`  | free text           |
| `boolean` | —                                   | radio Yes/No        |
| `integer` | optional `min`, `max`              | numeric input       |
| `date`    | optional `min`, `max`              | date picker         |

The orchestrator owns component selection — your subagent only declares the
constraint type and any known valid values. Never try to specify the UI component
directly.

### Multiple parts in one message

A single `TASK_STATE_INPUT_REQUIRED` message can carry a text explanation alongside
the DataPart. Order does not matter — the orchestrator buckets by type before rendering:

```json
{
  "parts": [
    {
      "text": "Your account qualifies for the following upgrades.",
      "mediaType": "text/plain"
    },
    {
      "data": {
        "context": { "current_type": "BASIC" },
        "input_request": {
          "field": "target_account_type",
          "constraints": { "type": "enum", "values": [...] }
        }
      },
      "mediaType": "application/json"
    }
  ]
}
```

### The response back

The orchestrator sends collected values back in a single `message/send` using
`input_response`. Field name mirrors exactly what was requested:

```json
{
  "message": {
    "role": "ROLE_USER",
    "contextId": "<same-ctx>",
    "parts": [
      {
        "data": {
          "input_response": {
            "field": "target_account_type",
            "value": "BUSINESS"
          }
        },
        "mediaType": "application/json"
      }
    ]
  }
}
```

One `input_response` per `INPUT_REQUIRED` turn. All fields collected in that turn
come back together.

---

## Agent Card declaration

Declare your skill in the Agent Card. Two skills for upstreams that support UI,
one skill for upstreams that do not:

```json
{
  "name": "Your Agent Name",
  "version": "1.0.0",
  "url": "https://your-agent.example.com/a2a",
  "capabilities": { "a2aVersion": "1.0" },
  "skills": [
    {
      "id": "your_skill_id",
      "name": "Human readable skill name",
      "description": "What this skill does and when to use it",
      "tags": ["relevant", "tags"],
      "inputModes":  ["application/json", "text/plain"],
      "outputModes": ["application/json"],
      "examples": [
        "A phrase a user might say to trigger this skill"
      ]
    }
  ]
}
```

If your upstream supports UI forms, add a second skill with the extension:

```json
{
  "id": "your_skill_id.input",
  "name": "Your Skill - User Input Collection",
  "extensions": [
    "https://yourcompany.com/extensions/lowcode-input/v1"
  ],
  "inputModes":  ["application/json"],
  "outputModes": ["application/json"]
}
```

---

## Reference files

Read these when you need detail on a specific topic:

- `references/task-lifecycle.md` — Full state machine, edge cases, error handling
- `references/payload-examples.md` — Complete end-to-end payload walkthrough
- `references/field-constraints.md` — Full constraint schema with examples
- `references/multi-turn-patterns.md` — Dependency chains, conditional fields,
  batching strategies
