# Projects

Projects are the top-level organizational unit in ProjectHub. Each project contains tasks, members, and associated activity. All Projects endpoints are scoped to your workspace.

**Base path:** `/v3/projects`  
**Required scopes:** `read:projects` (read), `write:projects` (create/update/archive)

---

## List Projects

`GET /projects`

Returns a paginated list of projects in the workspace, sorted by last updated time (newest first) by default. Only projects the authenticated user is a member of are returned.

### Query Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Pagination cursor from the previous page's `next_cursor` field. |
| `limit` | integer | No | Results per page. Range: 1–100. Default: `25`. |
| `status` | string | No | Filter by project status. One of: `active`, `archived`, `all`. Default: `active`. |
| `owner_id` | string | No | Filter by project owner user ID (e.g., `usr_01H8XVQZ3P5RFDGN7K4MWTYSE`). |
| `sort` | string | No | Sort field and direction. One of: `updated_at:desc`, `updated_at:asc`, `created_at:desc`, `name:asc`. Default: `updated_at:desc`. |

### Request

```bash
curl -G https://api.projecthub.example.com/v3/projects \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -d status=active \
  -d limit=10 \
  -d sort=updated_at:desc
```

### Response `200 OK`

```json
{
  "data": [
    {
      "id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "name": "Q2 Platform Migration",
      "description": "Migrate core services to Kubernetes",
      "status": "active",
      "owner_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "color": "#6366f1",
      "member_count": 8,
      "task_count": 42,
      "created_at": "2026-01-15T09:00:00Z",
      "updated_at": "2026-03-10T14:32:00Z"
    },
    {
      "id": "proj_01H9MNOP3P5RFDGN7K4MWTYBC",
      "name": "Design System v2",
      "description": "Unified component library for all product surfaces",
      "status": "active",
      "owner_id": "usr_01H9EFGH3P5RFDGN7K4MWTDEF",
      "color": "#10b981",
      "member_count": 4,
      "task_count": 18,
      "created_at": "2026-02-03T11:00:00Z",
      "updated_at": "2026-03-08T09:15:00Z"
    }
  ],
  "pagination": {
    "next_cursor": "eyJpZCI6InByb2pfMDFIQUJDRCJ9",
    "has_more": true,
    "total_count": 24
  }
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid `Authorization` header. |

---

## Create a Project

`POST /projects`

Creates a new project in the workspace. The authenticated user becomes the owner unless `owner_id` is explicitly set (requires `admin:workspace` scope to set a different owner).

### Request Body

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | **Yes** | Project name. Max 255 characters. |
| `description` | string | No | Longer description. Supports Markdown. Max 10,000 characters. |
| `owner_id` | string | No | User ID of the project owner. Defaults to the authenticated user. |
| `color` | string | No | Hex color code for UI display (e.g., `#6366f1`). |

### Request

```bash
curl -X POST https://api.projecthub.example.com/v3/projects \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Q3 Mobile App Redesign",
    "description": "Full redesign of iOS and Android apps based on H1 user research findings.",
    "owner_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
    "color": "#f59e0b"
  }'
```

### Response `201 Created`

```json
{
  "id": "proj_01HCDEF3P5RFDGN7K4MWTGHI",
  "name": "Q3 Mobile App Redesign",
  "description": "Full redesign of iOS and Android apps based on H1 user research findings.",
  "status": "active",
  "owner_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "color": "#f59e0b",
  "member_count": 1,
  "task_count": 0,
  "created_at": "2026-03-18T14:45:00Z",
  "updated_at": "2026-03-18T14:45:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 400 | `bad_request` | Malformed JSON body. |
| 401 | `authentication_required` | Missing or invalid credentials. |
| 422 | `validation_error` | `name` is blank, too long, or `color` is not a valid hex code. Check `error.details`. |

---

## Get a Project

`GET /projects/{project_id}`

Retrieves a single project by its ID. Returns a `404` if the project does not exist or the authenticated user is not a member.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | **Yes** | Project ID, prefixed with `proj_`. |

### Request

```bash
curl https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE \
  -H "Authorization: Bearer phub_live_sk_your_token_here"
```

### Response `200 OK`

```json
{
  "id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "name": "Q2 Platform Migration",
  "description": "Migrate core services to Kubernetes by end of Q2.",
  "status": "active",
  "owner_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "color": "#6366f1",
  "member_count": 8,
  "task_count": 42,
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-03-10T14:32:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid credentials. |
| 404 | `resource_not_found` | Project ID does not exist or the caller is not a member. |

---

## Update a Project

`PATCH /projects/{project_id}`

Partially updates a project. Only fields present in the request body are changed; omitted fields retain their current values. Only the project owner or a workspace admin may update a project.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | **Yes** | Project ID, prefixed with `proj_`. |

### Request Body

All fields are optional. At least one must be provided.

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | No | New project name. Max 255 characters. |
| `description` | string | No | New description. Supports Markdown. Max 10,000 characters. |
| `status` | string | No | `active` or `archived`. To archive a project, set this to `archived`. |
| `color` | string | No | Hex color code (e.g., `#10b981`). |

### Request

```bash
curl -X PATCH https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Q2 Platform Migration — Phase 2",
    "color": "#10b981"
  }'
```

### Response `200 OK`

```json
{
  "id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "name": "Q2 Platform Migration — Phase 2",
  "description": "Migrate core services to Kubernetes by end of Q2.",
  "status": "active",
  "owner_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "color": "#10b981",
  "member_count": 8,
  "task_count": 42,
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-03-18T15:02:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 400 | `bad_request` | Malformed JSON body. |
| 400 | `invalid_field_value` | `color` is not a valid hex code, or `status` is not a valid enum value. |
| 401 | `authentication_required` | Missing or invalid credentials. |
| 403 | `forbidden` | Caller is not the project owner or a workspace admin. |
| 404 | `resource_not_found` | Project ID does not exist. |

---

## Archive a Project

`DELETE /projects/{project_id}`

Archives the project. Archived projects are read-only: you cannot create or update tasks within them, and they are excluded from `GET /projects` responses by default (pass `status=archived` or `status=all` to include them). Archiving is reversible—restore a project by sending `PATCH /projects/{project_id}` with `{"status": "active"}`.

> **Note:** This endpoint is named `DELETE` for REST convention but performs a soft archive, not a permanent deletion. Permanent deletion is not supported via the API.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | **Yes** | Project ID, prefixed with `proj_`. |

### Request

```bash
curl -X DELETE https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE \
  -H "Authorization: Bearer phub_live_sk_your_token_here"
```

### Response `204 No Content`

No response body is returned on success.

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid credentials. |
| 403 | `forbidden` | Caller is not the project owner or a workspace admin. |
| 404 | `resource_not_found` | Project ID does not exist. |

---

## The Project Object

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique project identifier (prefix: `proj_`). |
| `name` | string | Project name. Max 255 characters. |
| `description` | string \| null | Project description. Markdown-formatted. Nullable. |
| `status` | string | `active` or `archived`. |
| `owner_id` | string | User ID of the project owner. |
| `color` | string | Hex color code used in the UI. |
| `member_count` | integer | Number of workspace members with access to this project. |
| `task_count` | integer | Total non-archived tasks in the project. |
| `created_at` | string (ISO 8601) | When the project was created. |
| `updated_at` | string (ISO 8601) | When the project was last modified. |
