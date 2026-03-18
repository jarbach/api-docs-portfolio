# Pagination

All list endpoints in the ProjectHub API use **cursor-based pagination**. This provides stable, consistent results even when records are created or deleted between page requests — unlike offset-based pagination, which can skip or repeat records.

## How It Works

Each list response includes a `pagination` object:

```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6InByb2pfMDFIQUJDRCJ9",
    "has_more": true,
    "total_count": 87
  }
}
```

| Field | Description |
|---|---|
| `next_cursor` | Opaque string to pass as `cursor` on the next request. `null` if no more pages. |
| `has_more` | `true` if additional records exist beyond this page. |
| `total_count` | Total matching records across all pages. |

Pass `next_cursor` as the `cursor` query parameter to retrieve the next page:

```bash
# First page
curl "https://api.projecthub.example.com/v3/projects?limit=25" \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"

# Second page — use next_cursor from first response
curl "https://api.projecthub.example.com/v3/projects?limit=25&cursor=eyJpZCI6InByb2pfMDFIQUJDRCJ9" \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
```

## Page Size

Use the `limit` parameter to control how many records each page returns (1–100, default 25):

```bash
curl "https://api.projecthub.example.com/v3/projects?limit=100" \
  -H "Authorization: Bearer phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
```

Larger pages mean fewer round-trips. For bulk exports, use `limit=100` to minimize requests.

## Iterating All Records

### Python: Manual Pagination

```python
import requests

API_TOKEN = "phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
BASE_URL = "https://api.projecthub.example.com/v3"
headers = {"Authorization": f"Bearer {API_TOKEN}"}

def list_all_projects():
    cursor = None
    while True:
        params = {"limit": 100}
        if cursor:
            params["cursor"] = cursor

        response = requests.get(f"{BASE_URL}/projects", headers=headers, params=params)
        response.raise_for_status()
        body = response.json()

        yield from body["data"]

        pagination = body["pagination"]
        if not pagination["has_more"]:
            break
        cursor = pagination["next_cursor"]


for project in list_all_projects():
    print(f"{project['id']}: {project['name']}")
```

### Python: Generator with Error Handling

```python
import time
import requests

def paginate(url, headers, params=None):
    """
    Generator that yields all items across all pages.
    Handles rate limits (429) with a 60-second back-off.
    """
    params = dict(params or {})
    params.setdefault("limit", 100)

    while True:
        response = requests.get(url, headers=headers, params=params)

        if response.status_code == 429:
            retry_after = int(response.headers.get("Retry-After", 60))
            print(f"Rate limited. Waiting {retry_after}s...")
            time.sleep(retry_after)
            continue

        response.raise_for_status()
        body = response.json()

        yield from body["data"]

        if not body["pagination"]["has_more"]:
            break

        params["cursor"] = body["pagination"]["next_cursor"]
        # Remove any date/filter params that don't carry forward cleanly
        # (cursor encodes the full position including sort state)
```

## Handling Page Boundaries

### Adding Filters

Filters narrow the result set but don't affect cursor validity:

```bash
curl "https://api.projecthub.example.com/v3/projects/proj_01H8XVQZ3P5RFDGN7K4MWTYSE/tasks?status=in_progress&limit=50" \
  -H "Authorization: Bearer phub_live_sk_..."
```

**Important:** Filters must stay consistent between pages. Changing `status` or `sort` while paginating produces undefined results. Start a new pagination sequence if you need different filters.

### Sorting

The sort order is encoded into the cursor. You cannot change the `sort` parameter mid-pagination — start fresh if you need a different order.

### Records Created Mid-Pagination

New records inserted after you started paginating may or may not appear depending on their sort position:

- If sorted by `created_at:desc` (newest first), new records appear on page 1. Re-request page 1 to capture them; records on subsequent pages remain stable.
- If sorted by `updated_at:desc` (most recently modified first), updates can reorder records. For change-detection use-cases, track `updated_at` and request pages sorted by `updated_at:asc` with a `since` filter.

### Deleted Records

Deleted records are excluded immediately from all pages. Cursors that encoded a now-deleted record still work — the API skips the deleted record transparently.

## Performance Tips

**Use the largest practical page size (`limit=100`)**. API overhead per request is constant regardless of page size. Fewer round-trips = lower latency and lower rate limit consumption.

**Store `next_cursor` during long-running exports**. If your export process restarts, you can resume from the last successful cursor rather than starting over.

**Avoid fetching `total_count` on every page**. `total_count` triggers a full count query. If you only need to detect whether there's more data, check `has_more` — it's O(1).

**Parallelize independent list operations**. If you're fetching tasks for 20 projects simultaneously, launch all 20 initial page requests in parallel. Just respect rate limits across the combined request rate.

```python
import concurrent.futures
import requests

def fetch_project_tasks(project_id, headers):
    tasks = []
    cursor = None
    while True:
        params = {"limit": 100}
        if cursor:
            params["cursor"] = cursor
        resp = requests.get(
            f"https://api.projecthub.example.com/v3/projects/{project_id}/tasks",
            headers=headers,
            params=params,
        )
        resp.raise_for_status()
        body = resp.json()
        tasks.extend(body["data"])
        if not body["pagination"]["has_more"]:
            break
        cursor = body["pagination"]["next_cursor"]
    return tasks


headers = {"Authorization": "Bearer phub_live_sk_..."}
project_ids = ["proj_01H8...", "proj_01H9...", "proj_01HA..."]

with concurrent.futures.ThreadPoolExecutor(max_workers=5) as executor:
    futures = {executor.submit(fetch_project_tasks, pid, headers): pid for pid in project_ids}
    for future in concurrent.futures.as_completed(futures):
        project_id = futures[future]
        tasks = future.result()
        print(f"{project_id}: {len(tasks)} tasks")
```
