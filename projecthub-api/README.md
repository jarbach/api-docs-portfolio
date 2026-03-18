# ProjectHub API

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![OpenAPI 3.0](https://img.shields.io/badge/OpenAPI-3.0-green.svg)
![Version](https://img.shields.io/badge/version-3.0.0-orange.svg)
![Rate Limit](https://img.shields.io/badge/rate%20limit-1000%20req%2Fmin-blue.svg)

The ProjectHub REST API gives you programmatic access to your projects, tasks, users, comments, and attachments. Build integrations, automate workflows, and connect ProjectHub to your existing toolchain.

## Who It's For

- **Backend engineers** building integrations between ProjectHub and internal tools
- **DevOps teams** automating project and task creation from CI/CD pipelines
- **Workspace admins** scripting bulk operations (imports, exports, migrations)
- **ISVs** embedding project management into their own products

## Documentation

| Section | Description |
|---|---|
| [Getting Started](docs/getting-started.md) | Account setup, API token, first call |
| [Authentication](docs/authentication.md) | OAuth 2.0, API tokens, scopes |
| [Pagination](docs/pagination.md) | Cursor-based pagination for list endpoints |
| [Rate Limits](docs/rate-limits.md) | Limits, headers, and backoff strategies |
| [Webhooks](docs/webhooks.md) | Event subscriptions and payload format |
| [Errors](docs/errors.md) | Error format and full code catalog |

## API Reference

| Resource | Description |
|---|---|
| [Projects](docs/api-reference/projects.md) | Create, read, update, and archive projects |
| [Tasks](docs/api-reference/tasks.md) | Task CRUD, assignment, and status management |
| [Users](docs/api-reference/users.md) | User lookup and workspace membership |

## OpenAPI Spec

Full specification: [`openapi.yaml`](openapi.yaml). Import into Postman, Insomnia, or generate an SDK with [OpenAPI Generator](https://openapi-generator.tech).

## Base URL

```
https://api.projecthub.example.com/v3
```

## Quick Example

```bash
curl https://api.projecthub.example.com/v3/projects \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
```

## SDKs

| Language | Package | Status |
|---|---|---|
| Python | `pip install projecthub-sdk` | ✅ Stable |
| Node.js | `npm install @projecthub/sdk` | ✅ Stable |
| Go | `go get github.com/projecthub/go-sdk` | ✅ Stable |
| Ruby | `gem install projecthub` | 🔧 Beta |
| Java | Maven: `com.projecthub:sdk:3.0.0` | ✅ Stable |

## License

MIT © 2026 ProjectHub, Inc.
