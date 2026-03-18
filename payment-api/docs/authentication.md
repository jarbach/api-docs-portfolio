# Authentication

The Payments API uses API keys to authenticate requests. All API requests must be made over HTTPS — requests over plain HTTP will be rejected.

## API Key Types

| Key type | Prefix | Purpose |
|---|---|---|
| Test secret | `sk_test_` | Full API access in sandbox (no real charges) |
| Live secret | `sk_live_` | Full API access in production |
| Test publishable | `pk_test_` | Client-side tokenization only |
| Live publishable | `pk_live_` | Client-side tokenization only |

**Secret keys** can create charges, customers, and refunds. Keep them on the server — never expose them in browser JavaScript, mobile apps, or public repositories.

**Publishable keys** are safe to embed in front-end code. They can only create single-use payment tokens (they cannot charge cards directly).

## Bearer Token Authentication

Pass your secret key as a Bearer token in the `Authorization` header:

```http
Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt
```

### curl

```bash
curl https://sandbox.api.payments.example.com/v1/balance \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt"
```

### Python

```python
import requests

headers = {"Authorization": "Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt"}
response = requests.get(
    "https://sandbox.api.payments.example.com/v1/balance",
    headers=headers,
)
```

## Alternative: X-API-Key Header

If your HTTP client doesn't support Bearer tokens, pass your key in the `X-API-Key` header instead:

```http
X-API-Key: sk_test_4eC39HqLyjWDarjtT7zdAznt
```

## Test vs. Live Keys

Your dashboard provides separate key sets for test and live mode. They are **not interchangeable**:

- Test keys only work on `sandbox.api.payments.example.com`
- Live keys only work on `api.payments.example.com`
- Passing a live key to the sandbox (or vice versa) returns a `401 authentication_error`

## Rotating Keys

If a secret key is compromised:

1. Go to **Dashboard → Settings → API Keys**
2. Click **Roll key** next to the compromised key
3. A new key is generated immediately; the old key is invalidated
4. Update your servers with the new key before the old one expires (you have a 24-hour grace period)

You can create multiple keys per environment and label them by service (e.g., `backend-api`, `payment-worker`) to limit blast radius if one is compromised.

## Security Best Practices

**Environment variables — not source code:**

```bash
# .env (git-ignored)
PAYMENTS_SECRET_KEY=sk_live_AbCdEfGhIjKlMnOpQrStUvWx
```

```python
import os

API_KEY = os.environ["PAYMENTS_SECRET_KEY"]
```

**Restrict key permissions.** If a service only processes refunds, use a key scoped to refund operations only (available on Team and Enterprise plans).

**Never log full request headers.** If you log HTTP traffic for debugging, redact the `Authorization` header:

```python
import logging

logging.getLogger("urllib3").setLevel(logging.WARNING)  # suppress header logs
```

**Rotate keys regularly**, even without a known compromise. Quarterly rotation is a sensible baseline for live keys.

**Use HTTPS exclusively.** The API rejects all plaintext HTTP connections. Ensure your TLS certificate chain is valid and not pinned to avoid failures during certificate renewal.

## Authentication Errors

| HTTP status | Error code | Cause |
|---|---|---|
| 401 | `invalid_api_key` | Key not recognized |
| 401 | `no_api_key` | `Authorization` header missing |
| 403 | `insufficient_permissions` | Key lacks the required scope |

See [Errors](errors.md) for full remediation guidance.
