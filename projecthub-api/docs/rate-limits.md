# Rate Limits

Rate limits protect the API's availability for all users. Limits are enforced per API token (or per OAuth application) using a sliding window.

## Limits by Plan

| Plan | Requests / minute | Burst (per second) |
|---|---|---|
| Free | 60 | 5 |
| Starter | 300 | 20 |
| Pro | 1,000 | 60 |
| Business | 3,000 | 150 |
| Enterprise | Custom | Custom |

Limits apply to the **workspace** (not per user). All tokens in the same workspace share the same quota.

## Rate Limit Headers

Every response (including successful ones) includes these headers:

| Header | Description | Example |
|---|---|---|
| `X-RateLimit-Limit` | Maximum requests per minute for this tier. | `1000` |
| `X-RateLimit-Remaining` | Requests remaining in the current window. | `943` |
| `X-RateLimit-Reset` | Unix timestamp when the window resets. | `1710000060` |
| `Retry-After` | Seconds to wait (only present on 429 responses). | `12` |

```python
import requests

response = requests.get(
    "https://api.projecthub.example.com/v3/projects",
    headers={"Authorization": "Bearer phub_live_sk_..."},
)

limit = int(response.headers["X-RateLimit-Limit"])
remaining = int(response.headers["X-RateLimit-Remaining"])
reset_at = int(response.headers["X-RateLimit-Reset"])

print(f"Used {limit - remaining}/{limit} requests this minute")
```

## Handling 429 Responses

When you exceed the rate limit, the API returns `429 Too Many Requests`:

```json
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "You have exceeded your rate limit of 1000 requests/minute.",
    "request_id": "req_01HXYZ789ABC123"
  }
}
```

Always check for `429` and respect the `Retry-After` header.

## Exponential Backoff with Jitter

For batch workloads, use exponential backoff with full jitter to spread retries across your fleet:

```python
import time
import random
import requests
from typing import Any

API_TOKEN = "phub_live_sk_4eC39HqLyjWDarjtT7zdAznt"
BASE_URL = "https://api.projecthub.example.com/v3"


def api_request(
    method: str,
    path: str,
    max_retries: int = 6,
    **kwargs,
) -> Any:
    """
    Makes an API request with exponential backoff on 429 and 5xx errors.
    Raises on non-retryable errors.
    """
    headers = kwargs.pop("headers", {})
    headers["Authorization"] = f"Bearer {API_TOKEN}"

    base_delay = 1.0  # seconds

    for attempt in range(max_retries):
        response = requests.request(
            method,
            f"{BASE_URL}{path}",
            headers=headers,
            **kwargs,
        )

        # Success
        if response.status_code < 400:
            return response.json()

        # Rate limited — use Retry-After if provided
        if response.status_code == 429:
            retry_after = float(response.headers.get("Retry-After", base_delay * (2 ** attempt)))
            jitter = random.uniform(0, retry_after * 0.1)
            wait = retry_after + jitter
            print(f"Rate limited (attempt {attempt + 1}). Waiting {wait:.1f}s...")
            time.sleep(wait)
            continue

        # Server errors — retry with backoff
        if response.status_code >= 500:
            if attempt == max_retries - 1:
                response.raise_for_status()
            delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
            print(f"Server error {response.status_code} (attempt {attempt + 1}). Waiting {delay:.1f}s...")
            time.sleep(delay)
            continue

        # Client errors (4xx except 429) — don't retry
        response.raise_for_status()

    raise RuntimeError(f"Exhausted {max_retries} retries for {method} {path}")


# Usage
projects = api_request("GET", "/projects", params={"limit": 100})
```

## Burst Limits

In addition to the per-minute limit, there is a per-second **burst limit**. Sending more than the burst limit in a single second is throttled even if the per-minute quota hasn't been reached.

For example, on the Pro plan (burst: 60/sec), sending 200 requests simultaneously will result in ~140 requests being throttled with a 429, even though 200 < 1,000 (the per-minute limit).

**Recommendation:** Spread concurrent requests across time using a token bucket or semaphore:

```python
import asyncio
import aiohttp
import time

class RateLimiter:
    """Simple token bucket rate limiter."""
    def __init__(self, rate: float, per: float = 1.0):
        self.rate = rate
        self.per = per
        self._allowance = rate
        self._last_check = time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self):
        async with self._lock:
            now = time.monotonic()
            elapsed = now - self._last_check
            self._last_check = now
            self._allowance += elapsed * (self.rate / self.per)
            self._allowance = min(self._allowance, self.rate)
            if self._allowance < 1.0:
                await asyncio.sleep((1.0 - self._allowance) * (self.per / self.rate))
                self._allowance = 0.0
            else:
                self._allowance -= 1.0


# Allow max 50 requests/second (conservative for Pro plan burst of 60)
limiter = RateLimiter(rate=50.0)

async def fetch(session, url, headers):
    await limiter.acquire()
    async with session.get(url, headers=headers) as resp:
        return await resp.json()
```

## Sustained vs. Burst Load

| Pattern | Risk | Mitigation |
|---|---|---|
| 1000 requests spread evenly over 60s (~16/sec) | Low | No action needed |
| 1000 requests in 10 seconds (100/sec) | High — burst exceeded | Rate limiter or queue |
| Nightly bulk export (10,000 records) | Medium — depends on data volume | Use `limit=100`, add delays |
| Real-time event-driven (1 request per user action) | Low | Monitor `X-RateLimit-Remaining` |

## Checking Your Current Quota

Your current rate limit tier is visible in the dashboard under **Settings → Billing → Plan**. To programmatically check quota headroom, inspect the response headers from any successful request:

```python
response = requests.get(
    "https://api.projecthub.example.com/v3/users/me",
    headers={"Authorization": "Bearer phub_live_sk_..."},
)
remaining = int(response.headers["X-RateLimit-Remaining"])
reset_ts = int(response.headers["X-RateLimit-Reset"])

if remaining < 50:
    print(f"Warning: only {remaining} requests left. Resets at {reset_ts}.")
```

## Increasing Your Limit

- **Upgrade your plan** at [app.projecthub.example.com/billing](https://app.projecthub.example.com/billing)
- **Enterprise limits** are configured by your account team — contact [sales@projecthub.example.com](mailto:sales@projecthub.example.com)
