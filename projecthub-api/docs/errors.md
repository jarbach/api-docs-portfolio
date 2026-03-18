# Errors

The ProjectHub API uses conventional HTTP status codes and a consistent JSON error envelope. Any response with a `4xx` or `5xx` status will include a structured error body you can parse programmatically.

---

## Error Response Structure

All error responses share the same top-level shape:

```json
{
  "error": {
    "code": "resource_not_found",
    "message": "Project proj_01H8XVQZ3P5RFDGN7K4MWTYSE was not found.",
    "details": [],
    "request_id": "req_01HXYZ789ABC123"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `error.code` | string | Machine-readable error code. Use this for programmatic branching. |
| `error.message` | string | Human-readable description. Do not parse this string—it may change. |
| `error.details` | array | Present on `400`/`422` responses. Contains per-field validation issues. |
| `error.request_id` | string | Unique identifier for this request. Include this when contacting support. |

### Validation Error Details

When the API returns `400` or `422`, the `details` array includes one object per invalid field:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed.",
    "details": [
      {
        "field": "name",
        "issue": "must not be blank"
      },
      {
        "field": "color",
        "issue": "must be a valid hex color code (e.g., #6366f1)"
      }
    ],
    "request_id": "req_01HXYZ789ABC456"
  }
}
```

---

## Error Code Catalog

### Authentication & Authorization

| Code | HTTP Status | Description | Resolution |
|---|---|---|---|
| `authentication_required` | 401 | No credentials were provided. | Add an `Authorization: Bearer <token>` header. |
| `invalid_token` | 401 | The token is malformed, expired, or revoked. | Regenerate your API token or refresh your OAuth access token. |
| `token_expired` | 401 | OAuth access token has expired. | Use your refresh token to obtain a new access token. |
| `insufficient_scope` | 403 | The token lacks the required OAuth scope for this operation. | Re-authorize with the required scopes (e.g., `write:projects`). |
| `forbidden` | 403 | The authenticated user does not have permission to perform this action. | Check that the user is a member of the project or has the required workspace role. |
| `workspace_suspended` | 403 | The workspace has been suspended due to a billing issue. | Resolve the billing issue in workspace settings. |

### Validation & Bad Requests

| Code | HTTP Status | Description | Resolution |
|---|---|---|---|
| `bad_request` | 400 | The request body is malformed or unparseable (e.g., invalid JSON). | Validate that the `Content-Type` is `application/json` and the body is well-formed. |
| `validation_error` | 422 | One or more fields failed validation. | Inspect `error.details` for field-level descriptions. |
| `missing_required_field` | 400 | A required field was omitted from the request body. | Check the `error.details` array to identify missing fields. |
| `invalid_field_value` | 400 | A field value is outside its allowed set or format. | Verify enums, date formats (`YYYY-MM-DD`), and string length limits. |

### Resource Errors

| Code | HTTP Status | Description | Resolution |
|---|---|---|---|
| `resource_not_found` | 404 | The requested resource does not exist, or you do not have access to it. | Verify the ID prefix matches the resource type (`proj_`, `task_`, `usr_`). |
| `conflict` | 409 | The operation conflicts with the current state of the resource (e.g., duplicate name within a workspace). | Modify the conflicting field and retry. |
| `resource_archived` | 422 | The target resource is archived and cannot be modified. | Unarchive the project first via `PATCH /projects/{project_id}`. |

### Request Size & Rate

| Code | HTTP Status | Description | Resolution |
|---|---|---|---|
| `payload_too_large` | 413 | The uploaded file exceeds the 100 MB limit. | Reduce the file size before uploading. |
| `rate_limit_exceeded` | 429 | You have exceeded the request rate for your account tier. | Wait until the `X-RateLimit-Reset` timestamp and retry. See [Rate Limits](rate-limits.md). |

### Server Errors

| Code | HTTP Status | Description | Resolution |
|---|---|---|---|
| `internal_server_error` | 500 | An unexpected error occurred on our servers. | Retry with exponential backoff. If the problem persists, contact support with the `request_id`. |
| `service_unavailable` | 503 | The API is temporarily unavailable (maintenance or an outage). | Check [status.projecthub.example.com](https://status.projecthub.example.com) and retry after a short delay. |
| `gateway_timeout` | 504 | The request timed out upstream. | Retry the request. If you are uploading large files or issuing complex queries, consider breaking the operation into smaller pieces. |

---

## Retryable vs. Non-Retryable Errors

Not all errors warrant a retry. Retrying a non-retryable error immediately will not help and may consume your rate limit quota.

### Retryable

These errors are transient and typically resolve on retry:

| Code | HTTP Status | Strategy |
|---|---|---|
| `rate_limit_exceeded` | 429 | Wait until `X-RateLimit-Reset`, then retry. |
| `internal_server_error` | 500 | Exponential backoff starting at 1 s (cap at 60 s). |
| `service_unavailable` | 503 | Exponential backoff; check status page. |
| `gateway_timeout` | 504 | Exponential backoff; break large requests into smaller chunks. |

### Non-Retryable

These errors indicate a problem with your request that a retry will not fix:

| Code | HTTP Status | Action Required |
|---|---|---|
| `authentication_required` | 401 | Add or fix your credentials. |
| `invalid_token` | 401 | Rotate or refresh the token. |
| `insufficient_scope` | 403 | Re-authorize with the correct scopes. |
| `forbidden` | 403 | Check permissions. |
| `bad_request` | 400 | Fix the request body. |
| `validation_error` | 422 | Fix the invalid fields. |
| `resource_not_found` | 404 | Verify the resource ID. |
| `payload_too_large` | 413 | Reduce file size. |

---

## Handling Errors in Python

The following example demonstrates a robust error-handling pattern using the `requests` library. It differentiates between retryable server errors and non-retryable client errors, and implements exponential backoff.

```python
import time
import requests

BASE_URL = "https://api.projecthub.example.com/v3"
API_TOKEN = "phub_live_sk_your_token_here"

RETRYABLE_STATUS_CODES = {429, 500, 503, 504}
MAX_RETRIES = 4
INITIAL_BACKOFF_SECONDS = 1.0


def projecthub_request(method: str, path: str, **kwargs) -> dict:
    """
    Make a ProjectHub API request with automatic retry on transient errors.

    Raises:
        ProjectHubAPIError: For non-retryable 4xx errors or exhausted retries.
    """
    url = f"{BASE_URL}{path}"
    headers = {
        "Authorization": f"Bearer {API_TOKEN}",
        "Content-Type": "application/json",
        "Accept": "application/json",
    }

    for attempt in range(MAX_RETRIES + 1):
        response = requests.request(method, url, headers=headers, **kwargs)

        if response.ok:
            return response.json()

        error_body = response.json().get("error", {})
        code = error_body.get("code", "unknown_error")
        message = error_body.get("message", "An unknown error occurred.")
        request_id = error_body.get("request_id", "")

        if response.status_code not in RETRYABLE_STATUS_CODES:
            # Non-retryable: surface to the caller immediately
            raise ProjectHubAPIError(
                status=response.status_code,
                code=code,
                message=message,
                request_id=request_id,
            )

        if attempt == MAX_RETRIES:
            raise ProjectHubAPIError(
                status=response.status_code,
                code=code,
                message=f"Exhausted {MAX_RETRIES} retries. Last error: {message}",
                request_id=request_id,
            )

        # For 429, respect the reset timestamp if present
        if response.status_code == 429:
            reset_at = int(response.headers.get("X-RateLimit-Reset", 0))
            wait = max(reset_at - time.time(), INITIAL_BACKOFF_SECONDS)
        else:
            wait = INITIAL_BACKOFF_SECONDS * (2 ** attempt)

        print(f"[retry {attempt + 1}/{MAX_RETRIES}] {code} — retrying in {wait:.1f}s")
        time.sleep(wait)


class ProjectHubAPIError(Exception):
    def __init__(self, status: int, code: str, message: str, request_id: str):
        self.status = status
        self.code = code
        self.message = message
        self.request_id = request_id
        super().__init__(f"[{status}] {code}: {message} (request_id={request_id})")


# --- Usage examples ---

# Fetch a project, handling specific error codes
try:
    project = projecthub_request("GET", "/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE")
    print(f"Project: {project['name']}")
except ProjectHubAPIError as e:
    if e.code == "resource_not_found":
        print("Project doesn't exist or you don't have access.")
    elif e.code in ("authentication_required", "invalid_token"):
        print("Check your API token.")
    elif e.code == "forbidden":
        print("You don't have permission to view this project.")
    else:
        print(f"Unexpected error: {e}  |  Support request_id: {e.request_id}")

# Create a task, inspecting validation details
try:
    task = projecthub_request(
        "POST",
        "/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE/tasks",
        json={
            "title": "",       # intentionally blank to trigger validation error
            "priority": "extreme",  # invalid enum value
        },
    )
except ProjectHubAPIError as e:
    if e.code == "validation_error":
        print("Validation failed — fix the following fields and retry.")
```

---

## Including `request_id` in Support Requests

Every error response includes a `request_id` in the error envelope and as an `X-Request-Id` response header. When opening a support ticket at [developers@projecthub.example.com](mailto:developers@projecthub.example.com), include:

1. The `request_id` value
2. The HTTP method and path
3. The approximate timestamp (UTC)

This allows the support team to locate the exact request in server logs.
