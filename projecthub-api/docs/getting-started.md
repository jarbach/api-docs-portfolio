# Getting Started

This guide walks you through your first ProjectHub API call in under 10 minutes.

## Step 1: Create Your Account

Sign up at [app.projecthub.example.com/register](https://app.projecthub.example.com/register). You'll need to verify your email before accessing the API.

During onboarding, a default workspace is created for you. Your workspace slug appears in the dashboard URL:
```
https://app.projecthub.example.com/ws/your-workspace-name
```

## Step 2: Generate an API Token

1. Go to **Settings → Developer → API Tokens**
2. Click **New Token**
3. Give it a descriptive name (e.g., `github-integration`) and select the required scopes
4. Click **Create** and copy the token immediately — it won't be shown again

API tokens are prefixed with:
- `phub_live_sk_` — production tokens
- `phub_test_sk_` — sandbox tokens

> Store tokens in environment variables, not source code. Rotate immediately if compromised.

## Step 3: Make Your First API Call

```bash
curl https://api.projecthub.example.com/v3/projects \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
```

A successful response returns HTTP `200` with a paginated list:

```json
{
  "data": [
    {
      "id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "name": "Q2 Platform Migration",
      "status": "active",
      "task_count": 42,
      "updated_at": "2026-03-10T14:32:00Z"
    }
  ],
  "pagination": {
    "next_cursor": null,
    "has_more": false,
    "total_count": 1
  }
}
```

### Python

```python
import requests

API_TOKEN = "phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
BASE_URL = "https://api.projecthub.example.com/v3"

headers = {"Authorization": f"Bearer {API_TOKEN}"}

response = requests.get(f"{BASE_URL}/projects", headers=headers)
response.raise_for_status()

projects = response.json()["data"]
for project in projects:
    print(f"{project['id']}: {project['name']} ({project['task_count']} tasks)")
```

## Step 4: Create a Project

```bash
curl -X POST https://api.projecthub.example.com/v3/projects \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "API Integration",
    "description": "Track our ProjectHub API integration work",
    "color": "#6366f1"
  }'
```

## Available SDKs

| Language | Install | Docs |
|---|---|---|
| Python | `pip install projecthub-sdk` | [Python SDK docs](#) |
| Node.js | `npm install @projecthub/sdk` | [Node.js SDK docs](#) |
| Go | `go get github.com/projecthub/go-sdk` | [Go SDK docs](#) |
| Ruby | `gem install projecthub` | [Ruby SDK docs](#) |
| Java | `com.projecthub:sdk:3.0.0` | [Java SDK docs](#) |

### Python SDK Example

```python
from projecthub import Client

client = Client(token="phub_live_sk_4eC39HqLyjWDarjtT7zdAznt")

# List projects
projects = client.projects.list()
for project in projects.auto_paginate():
    print(project.name)

# Create a task
task = client.tasks.create(
    project_id="proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
    title="Write integration tests",
    priority="high",
    due_date="2026-04-15",
)
```

## Rate Limits Overview

All API tokens are subject to rate limits based on your plan:

| Plan | Requests/minute | Burst |
|---|---|---|
| Free | 60 | 10/sec |
| Starter | 300 | 30/sec |
| Pro | 1,000 | 100/sec |
| Enterprise | Custom | Custom |

Limits are applied per token. Exceeded limits return `429 Too Many Requests` with a `Retry-After` header.

See [Rate Limits](rate-limits.md) for detailed guidance including backoff code examples.

## Next Steps

- [Authentication](authentication.md) — OAuth 2.0, scopes, token rotation
- [Pagination](pagination.md) — iterate large result sets efficiently
- [Rate Limits](rate-limits.md) — stay within limits, handle 429s
- [API Reference: Projects](api-reference/projects.md) — full project endpoint docs
