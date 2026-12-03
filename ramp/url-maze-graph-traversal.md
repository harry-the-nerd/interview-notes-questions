# URL Maze Graph Traversal

## Problem Overview

You are given a starting URL in a hidden maze. Calling a URL returns either:

1. A list of more URLs to visit
2. A success response that contains `"congrats"`
3. An error response or unexpected response body

Your task is to traverse the URL graph until you find the URL that reaches the success response.

This is usually asked in two parts:

1. First, solve the clean graph traversal problem with normal JSON responses.
2. Then, extend the solution to handle real HTTP behavior such as retries, unauthorized responses, passkeys, and malformed bodies.

The core problem is graph search. The follow-up tests whether the candidate can make the crawler robust without losing the graph traversal invariants.

## Part 1: Find The Exit URL

### Problem Statement

Implement a function:

```python
from typing import Optional

def find_exit_url(start_url: str, fetch_json) -> Optional[str]:
    pass
```

`fetch_json(url)` calls the URL and returns a JSON-like Python object.

For this part, assume:

- Every request succeeds.
- Every response is valid JSON.
- A response that contains `"congrats"` means the current URL is the exit.
- Otherwise, the response contains a list of next URLs under the key `"go_next"`.
- The URL graph may contain cycles.

Return the URL whose response contains `"congrats"`. If no exit is reachable, return `None`.

### Example

```python
maze = {
    "https://maze/start": {
        "go_next": ["https://maze/a", "https://maze/b"]
    },
    "https://maze/a": {
        "go_next": ["https://maze/c"]
    },
    "https://maze/b": {
        "go_next": ["https://maze/a"]
    },
    "https://maze/c": {
        "message": "Congrats, you found the exit!"
    },
}

def fetch_json(url):
    return maze[url]

find_exit_url("https://maze/start", fetch_json)
# Returns: "https://maze/c"
```

### Direct BFS Solution

Use BFS or DFS. BFS is convenient because it avoids recursion depth issues and makes it easy to track visited URLs.

```python
from collections import deque
from typing import Any, Callable, Optional

def contains_congrats(payload: Any) -> bool:
    if isinstance(payload, str):
        return "congrats" in payload.lower()

    if isinstance(payload, dict):
        return any(contains_congrats(value) for value in payload.values())

    if isinstance(payload, list):
        return any(contains_congrats(value) for value in payload)

    return False

def get_next_urls(payload: Any) -> list[str]:
    if not isinstance(payload, dict):
        return []

    next_urls = payload.get("go_next", [])
    if not isinstance(next_urls, list):
        return []

    return [
        url
        for url in next_urls
        if isinstance(url, str)
    ]

def find_exit_url(
    start_url: str,
    fetch_json: Callable[[str], Any],
) -> Optional[str]:
    queue = deque([start_url])
    visited = {start_url}

    while queue:
        url = queue.popleft()
        payload = fetch_json(url)

        if contains_congrats(payload):
            return url

        for next_url in get_next_urls(payload):
            if next_url in visited:
                continue

            visited.add(next_url)
            queue.append(next_url)

    return None
```

### Complexity

Let `V` be the number of reachable URLs and `E` be the number of directed links between them.

- Time: O(V + E), plus the cost of inspecting each response body
- Space: O(V)

## Part 2: Handle Status Codes, Retries, And Passkeys

### Follow-Up Prompt

The interviewer may then give a different URL endpoint and ask you to run the Part 1 solution. The simple solution no longer works because the API behaves more like a real service.

New behavior may include:

- `503` or `504` responses that should be retried
- `404` responses that should be treated as dead ends
- `401` responses for URLs that require authentication headers
- Successful responses that expose passkeys which must be stored and sent as headers on future requests
- Response bodies that are not always valid JSON
- Success text such as `"Congrats"` appearing in either JSON or raw text

### Problem Statement

Implement:

```python
from typing import Optional

def find_exit_url_resilient(start_url: str, fetch) -> Optional[str]:
    pass
```

`fetch(url, headers)` returns a response object with:

```python
response.status_code
response.body
```

Assume passkeys are returned by successful responses in one of these forms:

```python
{"passkeys": {"X-Maze-Key": "abc123"}}
{"key": {"X-Maze-Key": "abc123"}}
{"passkey": "abc123"}
```

If a string passkey is returned, send it as:

```python
{"X-Passkey": "<value>"}
```

### Key Design Decisions

1. **Retry transient failures**: Retry `503` and `504` a fixed number of times before giving up on that URL.
2. **Do not mark `401` URLs as permanently visited**: A URL that fails before a passkey is discovered may become reachable later.
3. **Requeue blocked URLs when headers change**: If a new passkey is captured, retry previously unauthorized URLs.
4. **Inspect raw body before JSON assumptions**: Success may be plain text, and some responses may not parse as JSON.
5. **Keep cycle protection**: Successfully processed URLs should still be marked visited.

### Resilient Solution

This solution reuses `contains_congrats` and `get_next_urls` from Part 1.

```python
from collections import defaultdict, deque
from dataclasses import dataclass
from typing import Any, Callable, Optional
import json

@dataclass
class Response:
    status_code: int
    body: Any

def parse_body(body: Any) -> Any:
    if isinstance(body, (dict, list)):
        return body

    if isinstance(body, str):
        try:
            return json.loads(body)
        except json.JSONDecodeError:
            return body

    return str(body)

def extract_passkeys(payload: Any) -> dict[str, str]:
    if not isinstance(payload, dict):
        return {}

    for field in ("passkeys", "key", "headers"):
        value = payload.get(field)
        if isinstance(value, dict):
            return {
                str(header_name): str(header_value)
                for header_name, header_value in value.items()
            }

    passkey = payload.get("passkey")
    if isinstance(passkey, str):
        return {"X-Passkey": passkey}

    return {}

def fetch_with_retry(
    url: str,
    fetch: Callable[[str, dict[str, str]], Response],
    headers: dict[str, str],
    max_retries: int,
) -> Response:
    for attempt in range(max_retries + 1):
        response = fetch(url, dict(headers))

        if response.status_code not in (503, 504):
            return response

        if attempt == max_retries:
            return response

    raise RuntimeError("unreachable")

def find_exit_url_resilient(
    start_url: str,
    fetch: Callable[[str, dict[str, str]], Response],
    max_retries: int = 5,
) -> Optional[str]:
    queue = deque([start_url])
    scheduled = {start_url}
    processed = set()

    headers: dict[str, str] = {}
    auth_version = 0
    blocked_auth_version: dict[str, int] = defaultdict(lambda: -1)

    def enqueue(url: str) -> None:
        if url in processed or url in scheduled:
            return

        scheduled.add(url)
        queue.append(url)

    while queue:
        url = queue.popleft()
        scheduled.discard(url)

        if url in processed:
            continue

        response = fetch_with_retry(url, fetch, headers, max_retries)

        if response.status_code == 401:
            blocked_auth_version[url] = auth_version
            continue

        if response.status_code == 404:
            processed.add(url)
            continue

        if response.status_code >= 400:
            processed.add(url)
            continue

        payload = parse_body(response.body)

        if contains_congrats(payload):
            return url

        new_headers = extract_passkeys(payload)
        if new_headers:
            before = dict(headers)
            headers.update(new_headers)

            if headers != before:
                auth_version += 1

                for blocked_url, seen_version in list(blocked_auth_version.items()):
                    if seen_version < auth_version:
                        enqueue(blocked_url)

        processed.add(url)

        for next_url in get_next_urls(payload):
            enqueue(next_url)

    return None
```

### Complexity

Let `V` be the number of reachable URLs, `E` be the number of links, `R` be the retry limit, and `A` be the number of times authentication headers change.

- Time: O((V + E) * (R + A)) in the worst case
- Space: O(V)

In typical interview cases, `R` is a small constant and `A` is limited by the number of discovered passkeys, so the traversal still behaves like O(V + E).

<!-- darkinterview-footer -->
---

*This question is free on DarkInterview. [Practice it in the browser](https://darkinterview.com/collections/ramp/questions/9c9978a5-b040-49ba-bef3-2797967a46eb), and browse the full, regularly updated [Ramp question bank](https://darkinterview.com/collections/ramp).*
