# Messaging API

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![OpenAPI 3.0](https://img.shields.io/badge/OpenAPI-3.0-green.svg)
![Version](https://img.shields.io/badge/version-2.1.0-orange.svg)

A carrier-grade messaging API for sending and receiving SMS and MMS at scale. Supports global delivery, delivery status webhooks, message redaction, and two-way messaging flows.

## What It Does

- **Send SMS/MMS** — Deliver messages to any E.164 number worldwide with optional media attachments
- **Track delivery** — Real-time status updates (queued → sent → delivered → read) via webhooks
- **Receive messages** — Handle inbound SMS/MMS through configurable webhook endpoints
- **Manage messages** — List, filter, and redact message content for compliance

## Documentation

| Section | Description |
|---|---|
| [Quickstart](docs/quickstart.md) | Send your first SMS in 3 minutes |
| [Webhooks](docs/webhooks.md) | Configure delivery status and inbound message webhooks |
| [Message Status](docs/message-status.md) | Full message lifecycle and failure codes |

## OpenAPI Spec

Full specification: [`openapi.yaml`](openapi.yaml). Compatible with Postman, Insomnia, Swagger UI, and any OpenAPI 3.0 toolchain.

## Base URL

```
https://api.messaging.example.com/v2
```

## Quick Example

```bash
curl -X POST https://api.messaging.example.com/v2/messages \
  -u "ACxxxxxxxxxxxxx:your_auth_token" \
  -d "To=+14155552671" \
  -d "From=+18005550100" \
  -d "Body=Hello from the Messaging API!"
```

## License

MIT © 2026 Messaging API Contributors
