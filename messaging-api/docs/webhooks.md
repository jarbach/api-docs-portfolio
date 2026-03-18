# Webhooks

Webhooks deliver real-time notifications to your server when message events occur — delivery confirmations, failures, inbound messages, and more.

## Overview

Rather than polling the API to check message status, configure a webhook endpoint and receive events automatically. Your endpoint receives an HTTP POST request from our servers within milliseconds of each status change.

## Configuring a Webhook

### Via the API

```bash
curl -X POST https://api.messaging.example.com/v2/webhooks \
  -u "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx:your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-app.example.com/webhooks/messaging",
    "events": ["message.delivered", "message.failed", "message.inbound"],
    "method": "POST"
  }'
```

### Via the Dashboard

1. Navigate to **Settings → Webhooks**
2. Click **Add Endpoint**
3. Enter your HTTPS URL and select events
4. Click **Save**

## Event Types

| Event | Trigger |
|---|---|
| `message.queued` | Message accepted and enqueued |
| `message.sending` | Message dispatched to carrier |
| `message.sent` | Carrier accepted the message |
| `message.delivered` | Carrier confirmed delivery to handset |
| `message.undelivered` | Delivery failed after carrier acceptance |
| `message.failed` | Message could not be sent |
| `message.inbound` | An inbound SMS/MMS was received |

## Webhook Payload

Each webhook is an HTTP POST with a JSON body:

```json
{
  "event": "message.delivered",
  "account_sid": "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "message_sid": "SM87105da94bff44b999e4e6eb90d8eb6a",
  "to": "+14155552671",
  "from": "+18005550100",
  "body": "Hello from the Messaging API!",
  "status": "delivered",
  "error_code": null,
  "error_message": null,
  "timestamp": "2026-03-10T21:00:02Z"
}
```

For inbound messages, the payload additionally includes:

```json
{
  "event": "message.inbound",
  "message_sid": "SM3b4e1f8a09c345e7b2d8a1234567890",
  "to": "+18005550100",
  "from": "+14155552671",
  "body": "STOP",
  "num_media": "0",
  "media": [],
  "timestamp": "2026-03-10T21:05:00Z"
}
```

## Signature Verification

Every webhook delivery includes an `X-Messaging-Signature` header. Verify this signature before processing the payload to ensure the request came from our servers.

### How It's Computed

```
HMAC-SHA256(signing_secret, timestamp + "." + raw_request_body)
```

Where `signing_secret` is the webhook signing secret from your dashboard (distinct from your Auth Token), and `timestamp` is the Unix timestamp from the `X-Messaging-Timestamp` header.

### Python Verification Example

```python
import hmac
import hashlib
import time
from flask import Flask, request, abort

app = Flask(__name__)

WEBHOOK_SECRET = "whsec_7f3c9b2a4d1e8f6c0a5b9d3e7f1c4a8b"


def verify_signature(payload: bytes, timestamp: str, signature: str) -> bool:
    """Returns True if the webhook signature is valid."""
    # Reject requests older than 5 minutes to prevent replay attacks
    if abs(time.time() - int(timestamp)) > 300:
        return False

    expected = hmac.new(
        WEBHOOK_SECRET.encode(),
        f"{timestamp}.".encode() + payload,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(expected, signature)


@app.route("/webhooks/messaging", methods=["POST"])
def handle_webhook():
    timestamp = request.headers.get("X-Messaging-Timestamp", "")
    signature = request.headers.get("X-Messaging-Signature", "")

    if not verify_signature(request.get_data(), timestamp, signature):
        abort(403)

    event = request.json
    print(f"Received event: {event['event']} for {event['message_sid']}")
    # Process the event ...

    return "", 200
```

> **Note:** Use `hmac.compare_digest` (not `==`) to prevent timing attacks.

## Retry Behavior

If your endpoint returns a non-2xx status code or times out (>30 seconds), we retry with exponential backoff:

| Attempt | Delay |
|---|---|
| 1 (initial) | Immediate |
| 2 | 5 seconds |
| 3 | 30 seconds |
| 4 | 2 minutes |
| 5 | 10 minutes |

After 5 failed attempts, the event is marked as undeliverable and written to your webhook failure log (visible in the dashboard).

## Best Practices for Idempotent Handlers

Webhooks may be delivered more than once (network retries, failover). Your handler **must be idempotent**.

**1. Deduplicate on `message_sid` + `event`:**

```python
import redis

r = redis.Redis()

@app.route("/webhooks/messaging", methods=["POST"])
def handle_webhook():
    # ... signature verification ...
    event = request.json
    dedup_key = f"{event['message_sid']}:{event['event']}"

    # Atomic set-if-not-exists with 24h TTL
    if not r.set(dedup_key, "1", ex=86400, nx=True):
        return "", 200  # Already processed; acknowledge without re-processing

    # Process event exactly once
    process_event(event)
    return "", 200
```

**2. Acknowledge immediately, process asynchronously:**

```python
from threading import Thread

@app.route("/webhooks/messaging", methods=["POST"])
def handle_webhook():
    # ... signature verification and dedup ...
    event = request.json
    Thread(target=process_event, args=(event,), daemon=True).start()
    return "", 200  # Return 200 before processing to avoid timeout retries
```

**3. Return 2xx even on business-logic errors.** Only return non-2xx if you want a retry. If your database is unreachable, return `503` to trigger a retry. If the event is processed but you encountered a logic error, log it and return `200` — retrying won't help.

## Testing Webhooks Locally

Use a tunneling tool like [ngrok](https://ngrok.com) to expose your local server:

```bash
ngrok http 5000
# Forwarding: https://a1b2c3d4.ngrok.io -> localhost:5000
```

Then register `https://a1b2c3d4.ngrok.io/webhooks/messaging` as your webhook URL in the sandbox.

Trigger test events from the dashboard under **Settings → Webhooks → Send Test Event**.
