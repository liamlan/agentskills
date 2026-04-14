# Payload Examples

Complete end-to-end walkthrough for the "change account type" scenario.
Use this as a copy-paste reference when implementing a new skill.

---

## Turn 1 — Orchestrator sends initial message to subagent

Orchestrator has already pre-fetched `account_number`, `full_name`, and
`current_account_type` from its registry. These are injected as context.

```json
POST /v1/message:send
A2A-Version: 1.0

{
  "message": {
    "messageId": "msg-001",
    "role": "ROLE_USER",
    "contextId": "ctx-456",
    "parts": [
      {
        "text": "I want to change my account type",
        "mediaType": "text/plain"
      },
      {
        "data": {
          "context": {
            "account_number": "ACC-001",
            "full_name": "John Smith",
            "current_account_type": "BASIC"
          }
        },
        "mediaType": "application/json"
      }
    ]
  }
}
```

---

## Turn 2 — Subagent returns INPUT_REQUIRED

Subagent ran eligibility check internally, determined valid upgrade paths,
and needs the user to choose.

```json
{
  "task": {
    "id": "task-123",
    "contextId": "ctx-456",
    "status": {
      "state": "TASK_STATE_INPUT_REQUIRED",
      "timestamp": "2026-04-14T10:00:00.000Z",
      "message": {
        "role": "ROLE_AGENT",
        "parts": [
          {
            "text": "Your account is currently BASIC. Based on your eligibility, you can upgrade to the following types.",
            "mediaType": "text/plain"
          },
          {
            "data": {
              "context": {
                "current_account_type": "BASIC",
                "ineligible_types": ["PREMIUM"],
                "ineligibility_reason": "credit_check_required"
              },
              "input_request": {
                "field": "target_account_type",
                "label": "Select new account type",
                "constraints": {
                  "type": "enum",
                  "values": [
                    { "value": "SAVINGS",  "label": "Savings Account" },
                    { "value": "CURRENT",  "label": "Current Account" },
                    { "value": "BUSINESS", "label": "Business Account" }
                  ]
                }
              }
            },
            "mediaType": "application/json"
          }
        ]
      }
    }
  }
}
```

---

## Turn 3 — Orchestrator sends user selection back

User picked BUSINESS. Orchestrator validated against original constraints before sending.

```json
POST /v1/message:send
A2A-Version: 1.0

{
  "message": {
    "messageId": "msg-002",
    "role": "ROLE_USER",
    "contextId": "ctx-456",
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

---

## Turn 4 — Subagent needs one more field

Subagent determined BUSINESS requires a registration number.

```json
{
  "task": {
    "id": "task-123",
    "contextId": "ctx-456",
    "status": {
      "state": "TASK_STATE_INPUT_REQUIRED",
      "timestamp": "2026-04-14T10:01:00.000Z",
      "message": {
        "role": "ROLE_AGENT",
        "parts": [
          {
            "text": "To set up a Business Account, we need your business registration number.",
            "mediaType": "text/plain"
          },
          {
            "data": {
              "context": {
                "selected_account_type": "BUSINESS",
                "requires_verification": true
              },
              "input_request": {
                "field": "business_registration_number",
                "label": "Business Registration Number",
                "constraints": {
                  "type": "string",
                  "pattern": "BRN-[0-9]{6}",
                  "placeholder": "e.g. BRN-123456"
                }
              }
            },
            "mediaType": "application/json"
          }
        ]
      }
    }
  }
}
```

---

## Turn 5 — Orchestrator sends validated free text input

```json
POST /v1/message:send
A2A-Version: 1.0

{
  "message": {
    "messageId": "msg-003",
    "role": "ROLE_USER",
    "contextId": "ctx-456",
    "parts": [
      {
        "data": {
          "input_response": {
            "field": "business_registration_number",
            "value": "BRN-789012"
          }
        },
        "mediaType": "application/json"
      }
    ]
  }
}
```

---

## Turn 6 — Subagent completes

```json
{
  "task": {
    "id": "task-123",
    "contextId": "ctx-456",
    "status": {
      "state": "TASK_STATE_COMPLETED",
      "timestamp": "2026-04-14T10:02:00.000Z"
    },
    "artifacts": [
      {
        "artifactId": "artifact-001",
        "parts": [
          {
            "data": {
              "result": {
                "success": true,
                "account_number": "ACC-001",
                "previous_type": "BASIC",
                "new_type": "BUSINESS",
                "effective_date": "2026-04-14"
              }
            },
            "mediaType": "application/json"
          }
        ]
      }
    ]
  }
}
```
