# Payments API

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![OpenAPI 3.0](https://img.shields.io/badge/OpenAPI-3.0-green.svg)
![Version](https://img.shields.io/badge/version-1.4.0-orange.svg)

A developer-first payment processing API for charging cards, managing customers, issuing refunds, and querying account balances. Built for reliability at scale with full idempotency support and PCI-compliant tokenization.

## What It Does

- **Charges** — Create one-time card charges with full 3DS2 support
- **Customers** — Store payment methods and billing details securely
- **Refunds** — Issue full or partial refunds against any captured charge
- **Balance** — Query available and pending account balances in real time

## Documentation

| Section | Description |
|---|---|
| [Quickstart](docs/quickstart.md) | Get your first charge running in 5 minutes |
| [Authentication](docs/authentication.md) | API keys, Bearer tokens, test vs. live mode |
| [API Reference](docs/api-reference.md) | Full endpoint reference with examples |
| [Errors](docs/errors.md) | Error codes, retry guidance, idempotency |

## OpenAPI Spec

The full OpenAPI 3.0 specification is available at [`openapi.yaml`](openapi.yaml). Import it directly into Postman, Insomnia, or any OpenAPI-compatible toolchain.

## Base URLs

| Environment | URL |
|---|---|
| Sandbox | `https://sandbox.api.payments.example.com/v1` |
| Production | `https://api.payments.example.com/v1` |

## Quick Example

```bash
curl -X POST https://sandbox.api.payments.example.com/v1/charges \
  -H "Authorization: Bearer sk_test_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 2000,
    "currency": "usd",
    "source": "tok_visa",
    "description": "Charge for jane.doe@example.com"
  }'
```

## License

MIT © 2026 Payments API Contributors
