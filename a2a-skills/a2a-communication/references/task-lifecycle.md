# Task Lifecycle

## State machine

```
                    ┌─────────────┐
                    │  SUBMITTED  │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   WORKING   │◄────────────────┐
                    └──────┬──────┘                 │
                           │                        │
             ┌─────────────┼─────────────┐          │
             │             │             │          │
    ┌────────▼──────┐      │    ┌────────▼───────┐  │
    │INPUT_REQUIRED │      │    │  AUTH_REQUIRED │  │
    └────────┬──────┘      │    └────────┬───────┘  │
             │             │             │          │
             │ (user/       │             │          │
             │  system      │             └──────────┘
             │  provides    │         (credentials
             │  data)       │          provided)
             └─────────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
   ┌──────▼─────┐  ┌───────▼──────┐  ┌─────▼────┐
   │ COMPLETED  │  │    FAILED    │  │ REJECTED │
   └────────────┘  └──────────────┘  └──────────┘

   (also: CANCELED — can occur from WORKING or INPUT_REQUIRED)
```

---

## State descriptions

**SUBMITTED** — Task received, not yet picked up by the agent.

**WORKING** — Agent is actively processing. May transition back here after
`INPUT_REQUIRED` once the needed data is provided.

**INPUT_REQUIRED** — Agent needs data before it can continue. The
`status.message` DataPart describes exactly what is needed. This is NOT
a failure — it is a deliberate pause to collect input.

**AUTH_REQUIRED** — Agent needs secondary authentication to proceed. The
orchestrator obtains credentials out-of-band and sends them back.

**COMPLETED** — Task finished successfully. Results are in `task.artifacts`.

**FAILED** — Task encountered an unrecoverable error. Check `status.message`
for the reason.

**REJECTED** — Agent refused to perform the task (e.g., outside its scope,
policy violation).

**CANCELED** — Task was canceled by the client before completion.

---

## Handling INPUT_REQUIRED

When you receive `INPUT_REQUIRED`:

1. Read `status.message.parts`
2. Find the DataPart with `input_request`
3. Absorb the `context` block into session silently
4. Generate the appropriate form / resolve from registry
5. Send collected value back via `message/send` on the same `contextId`

The subagent will transition back to `WORKING` upon receiving the response.

### What if you cannot satisfy the request?

If the orchestrator cannot collect the required data (e.g. user abandoned the
form, registry fetch failed), do not leave the task hanging. Send a cancellation:

```json
POST /v1/tasks/{taskId}:cancel
A2A-Version: 1.0
```

---

## Handling FAILED

Read `status.message` for the reason. Decide whether to:
- Retry the task from the beginning with a new `message/send`
- Surface the failure to the user
- Escalate to a fallback agent

Do not retry `INPUT_REQUIRED` tasks as if they were failures — they are not.

---

## Error response shape

Errors use `google.rpc.Status` format:

```json
{
  "code": 5,
  "message": "Task with ID 'task-123' not found",
  "details": [
    {
      "type": "type.googleapis.com/google.rpc.ErrorInfo",
      "reason": "TASK_NOT_FOUND",
      "domain": "a2a-protocol.org",
      "metadata": {
        "task_id": "task-123"
      }
    }
  ]
}
```

Common `reason` values: `TASK_NOT_FOUND`, `INVALID_MESSAGE`, `UNAUTHORIZED`,
`SKILL_NOT_FOUND`, `CONTEXT_EXPIRED`.

---

## Streaming vs polling

Prefer `message/stream` (SSE) over polling `tasks/get` when:
- Your upstream is a real-time chat service
- You need to react to `INPUT_REQUIRED` immediately
- Tasks are long-running

Use polling only when SSE is not supported or when you need to reconnect
after a disconnect.

SSE events arrive as JSON-RPC response objects. Discriminate by task state,
not by event position:

```typescript
eventSource.onmessage = (event) => {
  const task = JSON.parse(event.data).result
  if (task.status.state === "TASK_STATE_INPUT_REQUIRED") {
    handleInputRequired(task)
  }
}
```
