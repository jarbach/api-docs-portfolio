# Webhooks

Webhooks deliver event notifications to your server in real time as things happen in ProjectHub. Configure subscriptions for the events your integration cares about and receive a POST to your endpoint within seconds.

## Event Types

| Event | Description |
|---|---|
| `project.created` | A new project was created |
| `project.updated` | Project name, description, or metadata changed |
| `project.archived` | A project was archived |
| `task.created` | A new task was created in any project |
| `task.updated` | Task title, description, or metadata changed |
| `task.status_changed` | Task status transitioned (e.g., `todo` → `in_progress`) |
| `task.assigned` | Task was assigned or reassigned |
| `task.due_date_changed` | Task due date was set, changed, or cleared |
| `task.deleted` | Task was deleted |
| `comment.created` | A comment was added to a task |
| `comment.deleted` | A comment was deleted |
| `attachment.created` | A file was attached to a task |
| `member.added` | A user was added to the workspace |
| `member.removed` | A user was removed from the workspace |

## Creating a Webhook

```bash
curl -X POST https://api.projecthub.example.com/v3/webhooks \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-app.example.com/webhooks/projecthub",
    "events": [
      "task.created",
      "task.status_changed",
      "task.assigned"
    ]
  }'
```

The response includes a `secret` field — store this immediately, it's only returned once:

```json
{
  "id": "whk_01HXZ4ABC789DEF012GHI",
  "url": "https://your-app.example.com/webhooks/projecthub",
  "events": ["task.created", "task.status_changed", "task.assigned"],
  "active": true,
  "secret": "whsec_4a8b2c1d9e3f7a6b5c4d3e2f1a0b9c8d",
  "created_at": "2026-01-20T12:00:00Z"
}
```

## Webhook Payload Structure

```json
{
  "id": "evt_01HXYZ1P5RFDGN7K4MWTABC",
  "event": "task.status_changed",
  "timestamp": "2026-03-11T14:22:00Z",
  "workspace_id": "ws_01H8WS123XYZ",
  "actor": {
    "id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
    "name": "Jane Doe",
    "email": "jane.doe@example.com"
  },
  "data": {
    "task": {
      "id": "task_01H9ABCD3P5RFDGN7K4MWTABC",
      "project_id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "title": "Implement Kubernetes health checks",
      "status": "in_review",
      "previous_status": "in_progress",
      "assignee_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "updated_at": "2026-03-11T14:22:00Z"
    }
  }
}
```

**Top-level fields:**

| Field | Description |
|---|---|
| `id` | Unique event ID. Use for deduplication. |
| `event` | Event type string. |
| `timestamp` | ISO 8601 UTC timestamp of the event. |
| `workspace_id` | Workspace where the event occurred. |
| `actor` | User who triggered the event (`null` for system-generated events). |
| `data` | Event-specific payload (varies by event type). |

## Signature Verification

All webhook deliveries include:

- `X-ProjectHub-Signature`: `sha256=<HMAC-SHA256 hex digest>`
- `X-ProjectHub-Event`: event type string
- `X-ProjectHub-Delivery`: unique delivery ID

**Verification formula:**

```
signature = HMAC-SHA256(webhook_secret, raw_request_body)
expected_header = "sha256=" + hex(signature)
```

### Python (Flask)

```python
import hmac
import hashlib
from flask import Flask, request, abort

app = Flask(__name__)

WEBHOOK_SECRET = "whsec_4a8b2c1d9e3f7a6b5c4d3e2f1a0b9c8d"


def verify_signature(payload: bytes, header: str) -> bool:
    """Returns True if the signature header is valid."""
    if not header or not header.startswith("sha256="):
        return False
    provided = header[len("sha256="):]
    expected = hmac.new(
        WEBHOOK_SECRET.encode(),
        payload,
        hashlib.sha256,
    ).hexdigest()
    return hmac.compare_digest(expected, provided)


@app.route("/webhooks/projecthub", methods=["POST"])
def projecthub_webhook():
    sig = request.headers.get("X-ProjectHub-Signature", "")
    if not verify_signature(request.get_data(), sig):
        abort(403)

    event = request.json
    handle_event(event)
    return "", 200


def handle_event(event):
    match event["event"]:
        case "task.status_changed":
            task = event["data"]["task"]
            print(f"Task {task['id']} → {task['status']}")
        case "task.assigned":
            print(f"Task assigned: {event['data']}")
        case _:
            print(f"Unhandled event: {event['event']}")
```

### Node.js (Express)

```javascript
const express = require('express');
const crypto = require('crypto');
const app = express();

const WEBHOOK_SECRET = 'whsec_4a8b2c1d9e3f7a6b5c4d3e2f1a0b9c8d';

app.post('/webhooks/projecthub', express.raw({ type: 'application/json' }), (req, res) => {
  const signature = req.headers['x-projecthub-signature'];
  const expected = 'sha256=' + crypto
    .createHmac('sha256', WEBHOOK_SECRET)
    .update(req.body)
    .digest('hex');

  if (!crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected))) {
    return res.status(403).send('Invalid signature');
  }

  const event = JSON.parse(req.body);
  console.log(`Event: ${event.event} at ${event.timestamp}`);
  
  res.status(200).send('OK');
});
```

## Retry Policy

If your endpoint returns a non-2xx status code or doesn't respond within **30 seconds**, we retry:

| Attempt | Delay after failure |
|---|---|
| 2 | 10 seconds |
| 3 | 1 minute |
| 4 | 10 minutes |
| 5 | 1 hour |
| 6 (final) | 6 hours |

After 6 failed attempts the delivery is abandoned and marked as failed in your webhook delivery log.

Webhook delivery logs are visible in **Settings → Webhooks → [webhook name] → Deliveries**. Each entry shows the payload, response code, and response body, making it easy to debug failures.

## Best Practices

**Idempotency:** Use `event.id` as a deduplication key. The same event may be delivered more than once:

```python
import redis

r = redis.Redis()

def handle_event(event):
    key = f"webhook:seen:{event['id']}"
    if not r.set(key, "1", ex=86400, nx=True):
        return  # Already processed

    # Process exactly once
    process(event)
```

**Return 200 before processing:** Acknowledge immediately and process asynchronously to avoid delivery timeouts:

```python
from threading import Thread

@app.route("/webhooks/projecthub", methods=["POST"])
def projecthub_webhook():
    # ... verify signature ...
    event = request.json
    Thread(target=handle_event, args=(event,), daemon=True).start()
    return "", 200
```

**Handle unknown event types gracefully:** New event types may be added. Always include a default case in your event handler and return `200` — failing on unknown events causes unnecessary retries.

**Monitor delivery health:** Check your webhook delivery log periodically. A sustained failure rate indicates an endpoint issue — fix it before the 6-attempt limit expires and you lose events.

**Use HTTPS exclusively.** HTTP endpoints are rejected. Ensure your TLS certificate is valid and auto-renewing.
