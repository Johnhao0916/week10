# API Contract

## POST /api/intake

Receives a Cognitive Forge client intake form submission.

### Request

Content type:

```text
application/json
```

Body:

```json
{
  "company": "Northstar AI",
  "title": "CPO",
  "pain": "AI agent 在高風險場景自動執行，缺少反問、比較與人工覆核節點。",
  "email": "cpo@example.com"
}
```

### Validation

All fields are required.

Email must be a basic valid email format.

Reject empty strings after trimming whitespace.

### Success Response

Status:

```text
201 Created
```

Body:

```json
{
  "ok": true,
  "id": "generated-local-id",
  "message": "Submission received."
}
```

### Error Response

Status:

```text
400 Bad Request
```

Body:

```json
{
  "ok": false,
  "message": "Missing or invalid required fields."
}
```

## Optional GET /api/health

Status:

```text
200 OK
```

Body:

```json
{
  "ok": true
}
```

## Local Storage

Use one of these only:

- `data/submissions.json`
- `data/submissions.sqlite`

Do not use external services or external databases.

