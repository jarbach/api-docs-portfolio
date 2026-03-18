# Errors

The Payments API uses conventional HTTP status codes and returns a consistent error object on every failure.

## Error Object

```json
{
  "error": {
    "type": "card_error",
    "code": "card_declined",
    "message": "Your card was declined.",
    "param": null,
    "charge": "ch_3OqXkY2eZvKYlo2C0XYz1234",
    "doc_url": "https://docs.payments.example.com/errors/card_declined"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `type` | string | High-level error category (see types below). |
| `code` | string | Machine-readable error code. |
| `message` | string | Human-readable description suitable for logging; **do not display to end users verbatim**. |
| `param` | string \| null | The request parameter that caused the error, if applicable. |
| `charge` | string \| null | The charge ID associated with the error, if a charge was created. |
| `doc_url` | string | Link to documentation for this specific error. |

## Error Types

| Type | HTTP status | Meaning |
|---|---|---|
| `api_error` | 500, 503 | An unexpected error on our servers. |
| `authentication_error` | 401 | API key is missing, invalid, or expired. |
| `card_error` | 402 | The charge was rejected by the issuer. |
| `idempotency_error` | 409 | An idempotency key conflict occurred. |
| `invalid_request_error` | 400 | Malformed request or invalid parameters. |
| `rate_limit_error` | 429 | Too many requests; throttled. |

## Error Code Reference

### Card Errors (`type: card_error`)

| Code | Cause | Action |
|---|---|---|
| `card_declined` | Generic issuer decline. | Ask the user to try a different card or contact their bank. |
| `insufficient_funds` | Card has insufficient funds. | Ask the user to use a different card or add funds. |
| `incorrect_cvc` | CVC number doesn't match. | Ask the user to re-enter their CVC. |
| `expired_card` | Card expiry date is in the past. | Ask the user to update their card details. |
| `incorrect_number` | Card number fails Luhn check. | Ask the user to re-enter their card number. |
| `card_velocity_exceeded` | Too many charges in a short window. | Wait before retrying; suggest a different card. |
| `do_not_honor` | Issuer blocked the charge without a specific reason. | Ask the user to contact their bank. |
| `lost_card` | Card reported lost. | Do not retry. |
| `stolen_card` | Card reported stolen. | Do not retry. |
| `fraudulent` | Charge flagged as fraudulent. | Do not retry. |

### Invalid Request Errors (`type: invalid_request_error`)

| Code | Cause | Action |
|---|---|---|
| `missing_required_param` | A required field is absent. | Check `error.param` and add the missing field. |
| `invalid_param` | A field has an invalid value. | Check `error.param` and correct the value. |
| `amount_too_small` | Amount is below the minimum (50 USD cents). | Increase the amount. |
| `amount_too_large` | Amount exceeds per-charge limit. | Split into multiple charges or contact support. |
| `invalid_currency` | Currency code not supported. | Use a supported ISO 4217 code. |
| `invalid_source` | Token is invalid or already used. | Request a new token from the client. |
| `charge_already_refunded` | Attempting to refund a fully refunded charge. | No action needed; charge is already refunded. |
| `charge_not_captured` | Attempting to refund an uncaptured charge. | Capture or cancel the charge first. |
| `resource_missing` | The referenced object doesn't exist. | Verify the ID is correct and belongs to your account. |

### Authentication Errors (`type: authentication_error`)

| Code | Cause | Action |
|---|---|---|
| `no_api_key` | `Authorization` header missing. | Add the `Authorization: Bearer <key>` header. |
| `invalid_api_key` | Key not recognized. | Verify the key in your dashboard. |
| `insufficient_permissions` | Key lacks the required scope. | Use a key with appropriate permissions. |

### Rate Limit Errors (`type: rate_limit_error`)

| Code | Cause | Action |
|---|---|---|
| `rate_limit_exceeded` | Request rate exceeded account limits. | Back off and retry (see below). |

### API Errors (`type: api_error`)

| Code | Cause | Action |
|---|---|---|
| `api_error` | Unexpected server-side error. | Retry with exponential backoff; contact support if persistent. |
| `api_connection_error` | Network error reaching our servers. | Check connectivity and retry. |

---

## Retry Guidance

Not all errors should be retried. Retrying non-retryable errors wastes quota and can harm users.

| Error type | Retryable? | Notes |
|---|---|---|
| `api_error` | ✅ Yes | Use exponential backoff with jitter. |
| `rate_limit_error` | ✅ Yes | Respect the `Retry-After` header. |
| `card_error` (generic decline) | ⚠️ Once | Retry once with a fresh token; otherwise surface to user. |
| `card_error` (lost/stolen/fraud) | ❌ No | Never retry these. |
| `invalid_request_error` | ❌ No | Fix the request before retrying. |
| `authentication_error` | ❌ No | Fix credentials; retrying won't help. |

### Exponential Backoff

```python
import time
import random
import requests

def create_charge_with_retry(payload, api_key, max_retries=5):
    base_delay = 1.0  # seconds
    for attempt in range(max_retries):
        response = requests.post(
            "https://api.payments.example.com/v1/charges",
            headers={"Authorization": f"Bearer {api_key}"},
            json=payload,
        )
        if response.status_code in (200, 201):
            return response.json()
        
        error = response.json().get("error", {})
        error_type = error.get("type")

        # Don't retry non-retryable errors
        if error_type not in ("api_error", "rate_limit_error"):
            raise Exception(f"Non-retryable error: {error.get('code')}")

        if attempt == max_retries - 1:
            raise Exception("Max retries exceeded")

        # Exponential backoff with full jitter
        delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
        time.sleep(delay)
```

---

## Idempotency Keys

Supply an `Idempotency-Key` header on any `POST` request to safely retry without creating duplicates:

```bash
curl -X POST https://api.payments.example.com/v1/charges \
  -H "Authorization: Bearer sk_live_..." \
  -H "Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000" \
  -H "Content-Type: application/json" \
  -d '{"amount": 2000, "currency": "usd", "source": "tok_visa"}'
```

- Use a UUID or another sufficiently unique value per logical operation.
- If the original request succeeded, subsequent requests with the same key return the original response without executing the operation again.
- If the original request is still in flight, subsequent requests return `409 idempotency_error` with code `idempotency_key_in_use` — wait and retry.
- Idempotency keys expire after **24 hours**.
