# Users

The Users resource represents members of your workspace. User objects are read-only via the API—provisioning, role changes, and deactivation are managed through the workspace admin UI or the SCIM 2.0 provisioning endpoint (see [SCIM docs](https://developers.projecthub.example.com/scim)).

**Base path:** `/v3/users`  
**Required scopes:** `read:users` (both endpoints)

---

## List Users

`GET /users`

Returns a paginated list of users in the workspace. Results include all active members; deactivated users are excluded by default.

### Query Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Pagination cursor from the previous page's `next_cursor`. |
| `limit` | integer | No | Results per page. Range: 1–100. Default: `25`. |
| `role` | string | No | Filter by workspace role. One of: `admin`, `member`, `guest`. |
| `q` | string | No | Search by name or email using a prefix match (case-insensitive). E.g., `q=jane` matches `jane.doe@example.com` and `Jane Smith`. |

### Request

```bash
curl -G https://api.projecthub.example.com/v3/users \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -d role=member \
  -d q=jane \
  -d limit=10
```

### Response `200 OK`

```json
{
  "data": [
    {
      "id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "name": "Jane Doe",
      "email": "jane.doe@example.com",
      "avatar_url": "https://cdn.projecthub.example.com/avatars/usr_01H8XVQZ3P5RFDGN7K4MWTYSE.jpg",
      "role": "member",
      "timezone": "America/Los_Angeles",
      "created_at": "2025-09-01T08:00:00Z"
    },
    {
      "id": "usr_01H9JKLM3P5RFDGN7K4MWTJKL",
      "name": "Jane Park",
      "email": "jane.park@example.com",
      "avatar_url": null,
      "role": "member",
      "timezone": "America/New_York",
      "created_at": "2025-10-15T12:30:00Z"
    }
  ],
  "pagination": {
    "next_cursor": null,
    "has_more": false,
    "total_count": 2
  }
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid credentials. |
| 403 | `insufficient_scope` | Token does not include `read:users` scope. |

---

## Get a User

`GET /users/{user_id}`

Retrieves a single workspace user by their ID. Returns `404` if the user does not exist or is not a member of the same workspace as the caller.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `user_id` | string | **Yes** | User ID, prefixed with `usr_`. |

### Request

```bash
curl https://api.projecthub.example.com/v3/users/usr_01H8XVQZ3P5RFDGN7K4MWTYSE \
  -H "Authorization: Bearer phub_live_sk_your_token_here"
```

### Response `200 OK`

```json
{
  "id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "avatar_url": "https://cdn.projecthub.example.com/avatars/usr_01H8XVQZ3P5RFDGN7K4MWTYSE.jpg",
  "role": "admin",
  "timezone": "America/Los_Angeles",
  "created_at": "2025-09-01T08:00:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid credentials. |
| 403 | `insufficient_scope` | Token does not include `read:users` scope. |
| 404 | `resource_not_found` | User ID does not exist or is not in the caller's workspace. |

---

## The User Object

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique user identifier (prefix: `usr_`). |
| `name` | string | User's display name. |
| `email` | string | Primary email address. |
| `avatar_url` | string \| null | URL of the user's profile picture. Hosted on ProjectHub's CDN. Nullable if no avatar is set. |
| `role` | string | Workspace-level role: `admin`, `member`, or `guest`. |
| `timezone` | string | IANA timezone name (e.g., `America/Los_Angeles`, `Europe/Berlin`). |
| `created_at` | string (ISO 8601) | When the user joined the workspace. |

### Workspace Roles

| Role | Description |
|---|---|
| `admin` | Full access to workspace settings, billing, and all projects. Can manage members and roles. |
| `member` | Can create and manage projects they own, and contribute to projects they are a member of. |
| `guest` | Limited access. Can view and comment on specific projects they have been explicitly invited to. Cannot create projects. |

---

## Common Patterns

### Resolving Assignees on Tasks

When listing tasks, `assignee_id` contains a user ID. To display the assignee's name and avatar, fetch the user or maintain a client-side cache keyed by `usr_` ID:

```bash
# 1. List tasks
curl -G https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE/tasks \
  -H "Authorization: Bearer phub_live_sk_your_token_here"

# 2. Resolve a specific assignee
curl https://api.projecthub.example.com/v3/users/usr_01H8XVQZ3P5RFDGN7K4MWTYSE \
  -H "Authorization: Bearer phub_live_sk_your_token_here"
```

User profiles change infrequently. A short-lived cache (e.g., 5–15 minutes) significantly reduces API calls when rendering task lists.

### Building a Member Picker

Use the `q` search parameter to implement a type-ahead member picker in your integration:

```bash
# Search for members matching "ale" — returns Alex, Alejandro, Alena, etc.
curl -G https://api.projecthub.example.com/v3/users \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -d q=ale \
  -d role=member \
  -d limit=5
```

Debounce search requests at ~300 ms to stay well within rate limits.
