# Quickstart — Your First Charge in 5 Minutes

This guide walks you from zero to a successful test charge using the Payments API.

## Prerequisites

- A Payments API account ([sign up free](https://dashboard.payments.example.com/register))
- `curl` or Python 3.7+ installed

## Step 1: Get Your API Key

1. Log in to the [Dashboard](https://dashboard.payments.example.com).
2. Navigate to **Settings → API Keys**.
3. Copy your **test secret key** — it looks like `sk_test_4eC39HqLyjWDarjtT7zdAznt`.

> **Keep it secret.** Never expose your secret key in client-side code or public repositories.

## Step 2: Make Your First API Call

All requests hit the sandbox base URL:

```
https://sandbox.api.payments.example.com/v1
```

### curl

```bash
curl -X POST https://sandbox.api.payments.example.com/v1/charges \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 2000,
    "currency": "usd",
    "source": "tok_visa",
    "description": "Test charge — quickstart"
  }'
```

`amount` is in the **smallest currency unit** — `2000` = $20.00 USD. `tok_visa` is a built-in test token that simulates a successful Visa charge.

### Python

```python
import requests

API_KEY = "sk_test_4eC39HqLyjWDarjtT7zdAznt"
BASE_URL = "https://sandbox.api.payments.example.com/v1"

response = requests.post(
    f"{BASE_URL}/charges",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={
        "amount": 2000,
        "currency": "usd",
        "source": "tok_visa",
        "description": "Test charge — quickstart",
    },
)
charge = response.json()
print(charge["id"])      # ch_3OqXkY2eZvKYlo2C0XYz1234
print(charge["status"])  # succeeded
```

## Step 3: Handle the Response

A successful charge returns HTTP `201` with a Charge object:

```json
{
  "id": "ch_3OqXkY2eZvKYlo2C0XYz1234",
  "object": "charge",
  "amount": 2000,
  "currency": "usd",
  "status": "succeeded",
  "captured": true,
  "description": "Test charge — quickstart",
  "source": "tok_visa",
  "customer": null,
  "failure_code": null,
  "failure_message": null,
  "metadata": {},
  "created": 1710000000,
  "livemode": false
}
```

**Key fields to inspect:**

| Field | What to check |
|---|---|
| `status` | Must be `succeeded` before fulfilling an order |
| `captured` | `true` means funds are secured |
| `failure_code` | Non-null means the charge failed — see [Errors](errors.md) |
| `livemode` | `false` in sandbox, `true` in production |

## Step 4: Retrieve the Charge

```bash
curl https://sandbox.api.payments.example.com/v1/charges/ch_3OqXkY2eZvKYlo2C0XYz1234 \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt"
```

## Test vs. Live Mode

| | Test mode | Live mode |
|---|---|---|
| Key prefix | `sk_test_` | `sk_live_` |
| Base URL | `sandbox.api.payments.example.com/v1` | `api.payments.example.com/v1` |
| Charges real cards | No | Yes |
| Test tokens accepted | Yes | No |

Switch to live mode by replacing your test key with your live key and updating the base URL. **No code changes required.**

### Test Tokens

| Token | Behavior |
|---|---|
| `tok_visa` | Successful Visa charge |
| `tok_mastercard` | Successful Mastercard charge |
| `tok_chargeDeclined` | Declined — `card_declined` |
| `tok_cvcCheckFail` | Declined — `incorrect_cvc` |
| `tok_chargeDeclinedInsufficientFunds` | Declined — `insufficient_funds` |

## Next Steps

- [Authentication](authentication.md) — key types, rotation, and security
- [API Reference](api-reference.md) — all endpoints documented
- [Errors](errors.md) — handle every failure case
