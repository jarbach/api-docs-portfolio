# API Reference

Base URL: `https://api.payments.example.com/v1`  
Sandbox: `https://sandbox.api.payments.example.com/v1`

All requests require an `Authorization: Bearer <key>` header. All response bodies are JSON.

---

## Charges

A Charge represents a single debit against a payment source. Charges are immutable once created; to reverse a charge, create a [Refund](#refunds).

### POST /charges

Create a new charge.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `amount` | integer | ✅ | Amount in smallest currency unit (e.g., cents). Must be ≥ 50 for USD. |
| `currency` | string | ✅ | Lowercase ISO 4217 currency code (`usd`, `eur`, `gbp`, …). |
| `source` | string | ✅ | Payment token (`tok_*`) or payment method ID. |
| `customer` | string | ❌ | Customer ID to associate. If provided, `source` may be omitted to use their default source. |
| `description` | string | ❌ | Free-text description stored on the charge. |
| `capture` | boolean | ❌ | Default `true`. Set to `false` to authorize-only. |
| `metadata` | object | ❌ | Up to 50 key-value pairs. Values must be strings ≤ 500 chars. |

**Request**

```bash
curl -X POST https://sandbox.api.payments.example.com/v1/charges \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000" \
  -d '{
    "amount": 4999,
    "currency": "usd",
    "source": "tok_visa",
    "description": "Pro plan — monthly",
    "metadata": {"subscription_id": "sub_1001"}
  }'
```

**Response** `201 Created`

```json
{
  "id": "ch_3OqXkY2eZvKYlo2C0XYz1234",
  "object": "charge",
  "amount": 4999,
  "currency": "usd",
  "status": "succeeded",
  "captured": true,
  "description": "Pro plan — monthly",
  "source": "tok_visa",
  "customer": null,
  "failure_code": null,
  "failure_message": null,
  "metadata": {"subscription_id": "sub_1001"},
  "created": 1710000000,
  "livemode": false
}
```

**Error cases**

| Scenario | HTTP | `code` |
|---|---|---|
| Missing `amount` | 400 | `missing_required_param` |
| Amount below minimum | 400 | `amount_too_small` |
| Card declined | 402 | `card_declined` |
| Invalid currency | 400 | `invalid_currency` |
| Invalid token | 400 | `invalid_source` |

---

### GET /charges/{id}

Retrieve a charge by ID.

**Path parameters**

| Parameter | Type | Description |
|---|---|---|
| `id` | string | Charge ID (e.g., `ch_3OqXkY2eZvKYlo2C0XYz1234`) |

**Request**

```bash
curl https://sandbox.api.payments.example.com/v1/charges/ch_3OqXkY2eZvKYlo2C0XYz1234 \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt"
```

**Response** `200 OK`

```json
{
  "id": "ch_3OqXkY2eZvKYlo2C0XYz1234",
  "object": "charge",
  "amount": 4999,
  "currency": "usd",
  "status": "succeeded",
  "captured": true,
  "description": "Pro plan — monthly",
  "source": "tok_visa",
  "customer": null,
  "failure_code": null,
  "failure_message": null,
  "metadata": {"subscription_id": "sub_1001"},
  "created": 1710000000,
  "livemode": false
}
```

**Error cases**

| Scenario | HTTP | `code` |
|---|---|---|
| Charge not found | 404 | `resource_missing` |

---

## Customers

A Customer object lets you attach payment methods, track charges, and associate metadata with a real-world user or business.

### POST /customers

Create a new customer.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `email` | string | ❌ | Customer's email address. |
| `name` | string | ❌ | Full name. |
| `phone` | string | ❌ | E.164 formatted phone number. |
| `description` | string | ❌ | Internal description. |
| `metadata` | object | ❌ | Up to 50 key-value pairs. |

**Request**

```bash
curl -X POST https://sandbox.api.payments.example.com/v1/customers \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "jane.doe@example.com",
    "name": "Jane Doe",
    "metadata": {"user_id": "usr_8821"}
  }'
```

**Response** `201 Created`

```json
{
  "id": "cus_NffrFeUfNV2Hib",
  "object": "customer",
  "email": "jane.doe@example.com",
  "name": "Jane Doe",
  "phone": null,
  "description": null,
  "default_source": null,
  "metadata": {"user_id": "usr_8821"},
  "created": 1710000100,
  "livemode": false
}
```

---

### GET /customers/{id}

Retrieve a customer by ID.

**Request**

```bash
curl https://sandbox.api.payments.example.com/v1/customers/cus_NffrFeUfNV2Hib \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt"
```

**Response** `200 OK`

```json
{
  "id": "cus_NffrFeUfNV2Hib",
  "object": "customer",
  "email": "jane.doe@example.com",
  "name": "Jane Doe",
  "phone": null,
  "description": null,
  "default_source": null,
  "metadata": {"user_id": "usr_8821"},
  "created": 1710000100,
  "livemode": false
}
```

---

## Refunds

Refunds credit a charge back to the original payment method. They can be full or partial.

### POST /refunds

Create a refund.

**Parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| `charge` | string | ✅ | ID of the charge to refund. |
| `amount` | integer | ❌ | Amount to refund in smallest currency unit. Defaults to the full remaining charge amount. |
| `reason` | string | ❌ | One of `duplicate`, `fraudulent`, or `customer_request`. |
| `metadata` | object | ❌ | Key-value pairs. |

**Request**

```bash
curl -X POST https://sandbox.api.payments.example.com/v1/refunds \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 7f0e3a91-4b2c-4d88-9e17-abc123def456" \
  -d '{
    "charge": "ch_3OqXkY2eZvKYlo2C0XYz1234",
    "amount": 2500,
    "reason": "customer_request"
  }'
```

**Response** `201 Created`

```json
{
  "id": "re_3OqXkY2eZvKYlo2C1a2b3c4d",
  "object": "refund",
  "amount": 2500,
  "currency": "usd",
  "charge": "ch_3OqXkY2eZvKYlo2C0XYz1234",
  "status": "succeeded",
  "reason": "customer_request",
  "metadata": {},
  "created": 1710000200
}
```

**Error cases**

| Scenario | HTTP | `code` |
|---|---|---|
| Charge already fully refunded | 400 | `charge_already_refunded` |
| Refund amount exceeds charge | 400 | `amount_too_large` |
| Charge not captured | 400 | `charge_not_captured` |

---

## Balance

### GET /balance

Returns your current account balance.

**Request**

```bash
curl https://sandbox.api.payments.example.com/v1/balance \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt"
```

**Response** `200 OK`

```json
{
  "object": "balance",
  "livemode": false,
  "available": [
    {"amount": 75430, "currency": "usd"}
  ],
  "pending": [
    {"amount": 12540, "currency": "usd"}
  ]
}
```

**Fields**

| Field | Description |
|---|---|
| `available` | Funds that can be paid out immediately. |
| `pending` | Funds that have been collected but are still within the settlement window (typically T+2). |
