# Authentication

ProjectHub supports two authentication methods: **OAuth 2.0** for user-delegated access and **API tokens** for server-to-server integration.

## API Tokens

The simplest method. Generate a token in your workspace settings and use it as a Bearer token.

```http
Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt
```

### Token Prefixes

| Prefix | Environment |
|---|---|
| `phub_live_sk_` | Production |
| `phub_test_sk_` | Sandbox |

### Token Scopes

When creating a token, select only the scopes your integration needs:

| Scope | Description |
|---|---|
| `read:projects` | Read projects and their metadata |
| `write:projects` | Create, update, and archive projects |
| `read:tasks` | Read tasks, comments, and attachments |
| `write:tasks` | Create, update, and delete tasks |
| `read:users` | List workspace members |
| `admin:workspace` | Manage members, billing, and workspace settings |
| `webhooks:write` | Create and delete webhook subscriptions |

> Follow least-privilege: give each token only the scopes it actively uses.

---

## OAuth 2.0

Use OAuth for applications that act on behalf of individual users (apps, integrations listed on the marketplace).

ProjectHub supports two OAuth flows:

### Authorization Code Flow (User Authorization)

For applications where users explicitly grant access to their workspace.

**Step 1: Redirect the user to the authorization URL**

```
GET https://app.projecthub.example.com/oauth/authorize
  ?response_type=code
  &client_id=YOUR_CLIENT_ID
  &redirect_uri=https%3A%2F%2Fyour-app.example.com%2Fcallback
  &scope=read%3Aprojects+write%3Atasks
  &state=RANDOM_STATE_VALUE
```

| Parameter | Required | Description |
|---|---|---|
| `response_type` | ✅ | Always `code` |
| `client_id` | ✅ | Your application's client ID |
| `redirect_uri` | ✅ | Must match a registered redirect URI |
| `scope` | ✅ | Space-separated list of requested scopes |
| `state` | ✅ | Random value to prevent CSRF; verify on callback |

**Step 2: Handle the callback**

After authorization, the user is redirected to your `redirect_uri` with `code` and `state` parameters:

```
https://your-app.example.com/callback?code=AUTH_CODE&state=RANDOM_STATE_VALUE
```

Verify the `state` matches what you sent. Then exchange the code for tokens:

```bash
curl -X POST https://api.projecthub.example.com/v3/oauth/token \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "authorization_code",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "code": "AUTH_CODE",
    "redirect_uri": "https://your-app.example.com/callback"
  }'
```

```json
{
  "access_token": "phub_oauth_at_7f3c9b2a4d1e...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "phub_oauth_rt_8g4d0c3b5e2f...",
  "scope": "read:projects write:tasks"
}
```

**Step 3: Use the access token**

```http
Authorization: Bearer phub_oauth_at_7f3c9b2a4d1e...
```

### Client Credentials Flow (Server-to-Server)

For machine-to-machine integrations where no user authorization is needed.

```bash
curl -X POST https://api.projecthub.example.com/v3/oauth/token \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "client_credentials",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "scope": "read:projects write:tasks"
  }'
```

The response returns an access token without a refresh token (tokens are short-lived; request a new one when they expire).

---

## Token Refresh

OAuth access tokens expire after **1 hour**. Use the refresh token to obtain a new access token without requiring user interaction:

```bash
curl -X POST https://api.projecthub.example.com/v3/oauth/token \
  -H "Content-Type: application/json" \
  -d '{
    "grant_type": "refresh_token",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET",
    "refresh_token": "phub_oauth_rt_8g4d0c3b5e2f..."
  }'
```

Refresh tokens are valid for **90 days** and single-use — each refresh rotates the refresh token.

### Python: Auto-refresh Pattern

```python
import time
import requests

class ProjectHubClient:
    def __init__(self, client_id, client_secret, refresh_token):
        self.client_id = client_id
        self.client_secret = client_secret
        self.refresh_token = refresh_token
        self.access_token = None
        self.expires_at = 0

    def get_token(self):
        if time.time() >= self.expires_at - 60:  # refresh 60s before expiry
            self._refresh()
        return self.access_token

    def _refresh(self):
        resp = requests.post(
            "https://api.projecthub.example.com/v3/oauth/token",
            json={
                "grant_type": "refresh_token",
                "client_id": self.client_id,
                "client_secret": self.client_secret,
                "refresh_token": self.refresh_token,
            },
        )
        resp.raise_for_status()
        data = resp.json()
        self.access_token = data["access_token"]
        self.refresh_token = data["refresh_token"]  # rotated
        self.expires_at = time.time() + data["expires_in"]

    def request(self, method, path, **kwargs):
        headers = kwargs.pop("headers", {})
        headers["Authorization"] = f"Bearer {self.get_token()}"
        return requests.request(
            method,
            f"https://api.projecthub.example.com/v3{path}",
            headers=headers,
            **kwargs,
        )
```

---

## Revoking Access

**Revoke an OAuth token:**

```bash
curl -X POST https://api.projecthub.example.com/v3/oauth/revoke \
  -H "Content-Type: application/json" \
  -d '{
    "token": "phub_oauth_rt_8g4d0c3b5e2f...",
    "client_id": "YOUR_CLIENT_ID",
    "client_secret": "YOUR_CLIENT_SECRET"
  }'
```

Both access tokens and refresh tokens can be revoked. Revoking a refresh token immediately invalidates the associated access token.

**Revoke an API token:**  
Go to **Settings → Developer → API Tokens**, find the token, and click **Revoke**.

---

## Security Best Practices

- Store tokens in environment variables or a secrets manager (AWS Secrets Manager, HashiCorp Vault).
- Never log `Authorization` headers.
- Use short-lived OAuth tokens over long-lived static API tokens for user-facing integrations.
- Register redirect URIs exactly — wildcards are not permitted.
- Validate the `state` parameter on OAuth callbacks to prevent CSRF.
- Rotate API tokens quarterly for long-running integrations.
