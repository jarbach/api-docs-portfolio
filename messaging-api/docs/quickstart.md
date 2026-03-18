# Quickstart — Send Your First SMS in 3 Minutes

## Prerequisites

- A Messaging API account ([sign up](https://dashboard.messaging.example.com/register))
- A verified phone number in your account (provisioned from the dashboard)
- `curl` or Python 3.7+ installed

## Step 1: Get Your Credentials

1. Log in to the [Dashboard](https://dashboard.messaging.example.com).
2. Your **Account SID** and **Auth Token** are shown on the main page.
3. Copy both — you'll use them as HTTP Basic Auth credentials.

```
Account SID:  ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Auth Token:   your_auth_token_here
```

## Step 2: Send a Message

Replace `ACCOUNT_SID`, `AUTH_TOKEN`, `YOUR_MESSAGING_NUMBER`, and `RECIPIENT_NUMBER` with your values.

### curl

```bash
curl -X POST https://api.messaging.example.com/v2/messages \
  -u "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx:your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "+14155552671",
    "from": "+18005550100",
    "body": "Hello from the Messaging API! This is a test message."
  }'
```

### Python

```python
import requests
from requests.auth import HTTPBasicAuth

ACCOUNT_SID = "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
AUTH_TOKEN = "your_auth_token_here"
BASE_URL = "https://api.messaging.example.com/v2"

response = requests.post(
    f"{BASE_URL}/messages",
    auth=HTTPBasicAuth(ACCOUNT_SID, AUTH_TOKEN),
    json={
        "to": "+14155552671",
        "from": "+18005550100",
        "body": "Hello from the Messaging API! This is a test message.",
    },
)

message = response.json()
print(f"Message SID: {message['sid']}")
print(f"Status: {message['status']}")
```

## Step 3: Inspect the Response

A successful request returns HTTP `201`:

```json
{
  "sid": "SM87105da94bff44b999e4e6eb90d8eb6a",
  "account_sid": "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "to": "+14155552671",
  "from": "+18005550100",
  "body": "Hello from the Messaging API! This is a test message.",
  "status": "queued",
  "direction": "outbound-api",
  "num_segments": "1",
  "num_media": "0",
  "media": [],
  "error_code": null,
  "error_message": null,
  "date_created": "2026-03-10T21:00:00Z",
  "date_updated": "2026-03-10T21:00:00Z",
  "date_sent": null,
  "price": null,
  "price_unit": "USD"
}
```

**The message starts as `queued`.** As delivery progresses it transitions through `sending → sent → delivered`. Save the `sid` to poll for status updates or configure a webhook.

## Step 4: Check Delivery Status

```bash
curl https://api.messaging.example.com/v2/messages/SM87105da94bff44b999e4e6eb90d8eb6a \
  -u "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx:your_auth_token_here"
```

Or use a webhook to get notified automatically — see [Webhooks](webhooks.md).

## Sending MMS

Include a `media_url` array with publicly accessible URLs:

```python
response = requests.post(
    f"{BASE_URL}/messages",
    auth=HTTPBasicAuth(ACCOUNT_SID, AUTH_TOKEN),
    json={
        "to": "+14155552671",
        "from": "+18005550100",
        "body": "Here's your invoice.",
        "media_url": ["https://cdn.example.com/invoices/inv_1042.pdf"],
    },
)
```

Supported media types: `image/jpeg`, `image/png`, `image/gif`, `application/pdf`, `video/mp4`. Max total size: 5 MB.

## Test Numbers

In the sandbox environment, these numbers behave predictably without sending real SMS:

| Number | Behavior |
|---|---|
| `+15005550001` | Invalid number error |
| `+15005550006` | Landline — message cannot be delivered |
| `+15005550007` | Carrier blocked |
| Any other valid E.164 | Simulated success |

## Next Steps

- [Webhooks](webhooks.md) — receive delivery status notifications
- [Message Status](message-status.md) — understand every status code
