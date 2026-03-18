# Tasks

Tasks are the primary unit of work within a project. Each task belongs to exactly one project, can be assigned to a user, and tracks status, priority, due date, labels, comments, and file attachments.

**Base paths:** `/v3/projects/{project_id}/tasks` (list, create), `/v3/tasks/{task_id}` (get, update, delete)  
**Required scopes:** `read:projects` (read), `write:projects` (create/update/delete)

---

## List Tasks

`GET /projects/{project_id}/tasks`

Returns a paginated list of tasks within the specified project, ordered by priority (descending) by default. Only returns tasks in projects the authenticated user is a member of.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | **Yes** | Project ID, prefixed with `proj_`. |

### Query Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Pagination cursor from the previous page's `next_cursor`. |
| `limit` | integer | No | Results per page. Range: 1–100. Default: `25`. |
| `status` | string | No | Filter by task status. One of: `todo`, `in_progress`, `in_review`, `done`, `cancelled`. |
| `assignee_id` | string | No | Filter to tasks assigned to a specific user ID. |
| `sort` | string | No | Sort field and direction. One of: `priority:desc`, `due_date:asc`, `created_at:desc`, `updated_at:desc`. Default: `priority:desc`. |

### Request

```bash
curl -G https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE/tasks \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -d status=in_progress \
  -d sort=due_date:asc \
  -d limit=20
```

### Response `200 OK`

```json
{
  "data": [
    {
      "id": "task_01H9ABCD3P5RFDGN7K4MWTABC",
      "project_id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "title": "Implement Kubernetes health checks",
      "description": "Add liveness and readiness probes to all deployments per runbook v2.",
      "status": "in_progress",
      "priority": "high",
      "assignee_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "due_date": "2026-04-01",
      "labels": ["infrastructure", "backend"],
      "attachment_count": 2,
      "comment_count": 5,
      "created_by": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "created_at": "2026-02-01T10:00:00Z",
      "updated_at": "2026-03-12T08:45:00Z"
    },
    {
      "id": "task_01HBCDE3P5RFDGN7K4MWTDEF",
      "project_id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "title": "Configure Horizontal Pod Autoscaler",
      "description": null,
      "status": "in_progress",
      "priority": "medium",
      "assignee_id": "usr_01H9EFGH3P5RFDGN7K4MWTDEF",
      "due_date": "2026-04-15",
      "labels": ["infrastructure"],
      "attachment_count": 0,
      "comment_count": 1,
      "created_by": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
      "created_at": "2026-02-10T14:00:00Z",
      "updated_at": "2026-03-11T16:20:00Z"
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
| 404 | `resource_not_found` | Project ID does not exist or caller is not a member. |

---

## Create a Task

`POST /projects/{project_id}/tasks`

Creates a new task within the specified project. The authenticated user becomes the task creator. Tasks in archived projects cannot be created.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | **Yes** | Project ID, prefixed with `proj_`. |

### Request Body

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | **Yes** | Task title. Max 500 characters. |
| `description` | string | No | Detailed description. Supports Markdown. Max 50,000 characters. |
| `assignee_id` | string | No | User ID to assign the task to. Must be a member of the project. |
| `priority` | string | No | One of: `critical`, `high`, `medium`, `low`, `none`. Default: `none`. |
| `due_date` | string | No | Due date in `YYYY-MM-DD` format. |
| `labels` | array of strings | No | Free-form labels for filtering and grouping (e.g., `["backend", "security"]`). |

### Request

```bash
curl -X POST https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE/tasks \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Set up staging environment namespace",
    "description": "Create a dedicated Kubernetes namespace for staging with resource quotas.",
    "assignee_id": "usr_01H9EFGH3P5RFDGN7K4MWTDEF",
    "priority": "high",
    "due_date": "2026-03-28",
    "labels": ["infrastructure", "devops"]
  }'
```

### Response `201 Created`

```json
{
  "id": "task_01HCFGH3P5RFDGN7K4MWTGHI",
  "project_id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "title": "Set up staging environment namespace",
  "description": "Create a dedicated Kubernetes namespace for staging with resource quotas.",
  "status": "todo",
  "priority": "high",
  "assignee_id": "usr_01H9EFGH3P5RFDGN7K4MWTDEF",
  "due_date": "2026-03-28",
  "labels": ["infrastructure", "devops"],
  "attachment_count": 0,
  "comment_count": 0,
  "created_by": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "created_at": "2026-03-18T15:10:00Z",
  "updated_at": "2026-03-18T15:10:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 400 | `bad_request` | Malformed JSON body. |
| 400 | `invalid_field_value` | `priority` is not a valid enum, `due_date` is not in `YYYY-MM-DD` format, or `assignee_id` is not a project member. |
| 401 | `authentication_required` | Missing or invalid credentials. |
| 404 | `resource_not_found` | Project ID does not exist or caller is not a member. |
| 422 | `resource_archived` | The target project is archived. Unarchive it before adding tasks. |

---

## Get a Task

`GET /tasks/{task_id}`

Retrieves a single task by its ID. Returns `404` if the task does not exist or the caller is not a member of the task's parent project.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `task_id` | string | **Yes** | Task ID, prefixed with `task_`. |

### Request

```bash
curl https://api.projecthub.example.com/v3/tasks/task_01H9ABCD3P5RFDGN7K4MWTABC \
  -H "Authorization: Bearer phub_live_sk_your_token_here"
```

### Response `200 OK`

```json
{
  "id": "task_01H9ABCD3P5RFDGN7K4MWTABC",
  "project_id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "title": "Implement Kubernetes health checks",
  "description": "Add liveness and readiness probes to all deployments per runbook v2.",
  "status": "in_progress",
  "priority": "high",
  "assignee_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "due_date": "2026-04-01",
  "labels": ["infrastructure", "backend"],
  "attachment_count": 2,
  "comment_count": 5,
  "created_by": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "created_at": "2026-02-01T10:00:00Z",
  "updated_at": "2026-03-12T08:45:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid credentials. |
| 404 | `resource_not_found` | Task ID does not exist or caller is not a project member. |

---

## Update a Task

`PATCH /tasks/{task_id}`

Partially updates a task. Only the fields present in the request body are modified. To unset a nullable field (`assignee_id`, `due_date`), pass the field explicitly as `null`.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `task_id` | string | **Yes** | Task ID, prefixed with `task_`. |

### Request Body

All fields are optional. At least one must be provided.

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | No | New task title. Max 500 characters. |
| `description` | string \| null | No | New description. Pass `null` to clear it. |
| `status` | string | No | One of: `todo`, `in_progress`, `in_review`, `done`, `cancelled`. |
| `priority` | string | No | One of: `critical`, `high`, `medium`, `low`, `none`. |
| `assignee_id` | string \| null | No | User ID of the assignee, or `null` to unassign. |
| `due_date` | string \| null | No | Due date in `YYYY-MM-DD`, or `null` to clear it. |
| `labels` | array of strings | No | Replaces the entire labels array. Pass `[]` to clear all labels. |

### Request

```bash
curl -X PATCH https://api.projecthub.example.com/v3/tasks/task_01H9ABCD3P5RFDGN7K4MWTABC \
  -H "Authorization: Bearer phub_live_sk_your_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "in_review",
    "priority": "critical",
    "due_date": "2026-03-25"
  }'
```

### Response `200 OK`

```json
{
  "id": "task_01H9ABCD3P5RFDGN7K4MWTABC",
  "project_id": "proj_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "title": "Implement Kubernetes health checks",
  "description": "Add liveness and readiness probes to all deployments per runbook v2.",
  "status": "in_review",
  "priority": "critical",
  "assignee_id": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "due_date": "2026-03-25",
  "labels": ["infrastructure", "backend"],
  "attachment_count": 2,
  "comment_count": 5,
  "created_by": "usr_01H8XVQZ3P5RFDGN7K4MWTYSE",
  "created_at": "2026-02-01T10:00:00Z",
  "updated_at": "2026-03-18T15:30:00Z"
}
```

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 400 | `bad_request` | Malformed JSON body. |
| 400 | `invalid_field_value` | Invalid `status` or `priority` enum, or bad `due_date` format. |
| 401 | `authentication_required` | Missing or invalid credentials. |
| 403 | `forbidden` | Caller does not have write access to this project. |
| 404 | `resource_not_found` | Task ID does not exist or caller is not a project member. |
| 422 | `resource_archived` | The parent project is archived. |

---

## Delete a Task

`DELETE /tasks/{task_id}`

Permanently deletes a task. This action is irreversible—all associated comments and attachments are also deleted. Only the task creator, the project owner, or a workspace admin can delete a task.

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `task_id` | string | **Yes** | Task ID, prefixed with `task_`. |

### Request

```bash
curl -X DELETE https://api.projecthub.example.com/v3/tasks/task_01H9ABCD3P5RFDGN7K4MWTABC \
  -H "Authorization: Bearer phub_live_sk_your_token_here"
```

### Response `204 No Content`

No response body is returned on success.

### Error Cases

| Status | Code | Cause |
|---|---|---|
| 401 | `authentication_required` | Missing or invalid credentials. |
| 403 | `forbidden` | Caller is not the task creator, project owner, or workspace admin. |
| 404 | `resource_not_found` | Task ID does not exist or caller is not a project member. |

---

## The Task Object

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique task identifier (prefix: `task_`). |
| `project_id` | string | ID of the parent project. |
| `title` | string | Task title. Max 500 characters. |
| `description` | string \| null | Task description. Markdown-formatted. Nullable. |
| `status` | string | One of: `todo`, `in_progress`, `in_review`, `done`, `cancelled`. |
| `priority` | string | One of: `critical`, `high`, `medium`, `low`, `none`. |
| `assignee_id` | string \| null | User ID of the assignee. Nullable. |
| `due_date` | string \| null | Due date in `YYYY-MM-DD` format. Nullable. |
| `labels` | array of strings | Free-form labels. |
| `attachment_count` | integer | Number of file attachments on this task. |
| `comment_count` | integer | Number of comments on this task. |
| `created_by` | string | User ID of the task creator. |
| `created_at` | string (ISO 8601) | When the task was created. |
| `updated_at` | string (ISO 8601) | When the task was last modified. |

---

## Task Status Transitions

Tasks move through a standard workflow. While the API does not enforce a strict state machine, the following transitions reflect typical usage:

```
todo → in_progress → in_review → done
                                → todo  (back to rework)
         * → cancelled
```

Any status can be set directly via the API. `cancelled` tasks are excluded from `task_count` on the project object but remain queryable by passing `status=cancelled`.
