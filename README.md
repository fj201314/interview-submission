# interview-submission

This repository contains a single Python script (`Question 1`) that demonstrates a basic multi-threaded email harvesting workflow. It pulls mock comment data from [JSONPlaceholder](https://jsonplaceholder.typicode.com), extracts the `email` field from each comment, and writes the results to `test.txt`.

## Requirements

- Python 3.10+
- `pip` (or another package manager) to install dependencies
- Internet access so the crawler can reach `jsonplaceholder.typicode.com`

Install the lone runtime dependency:

```bash
python -m venv .venv && source .venv/bin/activate
pip install requests
```

## Running the crawler

```bash
python "Question 1"
```

What happens when you run the script:

1. A list of 100 comment-endpoint URLs is generated (`/posts/1/comments` … `/posts/100/comments`).
2. `caseForThreading` uses `divideUrL` to split those URLs into evenly sized chunks for the requested thread count (10 by default).
3. Each thread invokes `action(task_name, url_chunk)`, fetches its assigned URLs, and appends all discovered email addresses to `test.txt`.

> **Note:** The file name contains a space. When executing or importing it, wrap the path in quotes (as shown above).

## Generated artifacts

- `test.txt` – appended to every time `action` runs. Remove it between test runs if you want a clean slate.

## API reference

Because the file name is not a valid Python module identifier, use `importlib.machinery.SourceFileLoader` whenever you need to import the functions interactively:

```bash
python - <<'PY'
from importlib.machinery import SourceFileLoader
crawler = SourceFileLoader("crawler", "Question 1").load_module()
print(crawler)  # provides module-level access to the functions below
PY
```

### `action(task: str, urls: list[str])`

Multi-threaded worker that fetches comment payloads for the provided URLs and appends all `email` fields to `test.txt`.

- **Parameters**
  - `task`: Human-readable identifier used only for logging (e.g., `"task3"`).
  - `urls`: List of fully qualified JSONPlaceholder comment endpoints that this worker should process.
- **Returns**: `None`. Progress is communicated via stdout, and emails are persisted to `test.txt`.
- **Side effects**: Appends to `test.txt` using UTF-8 encoding. Multiple threads write to the same file sequentially because each opens the file in append mode.
- **Errors**: Network errors from `requests.get` or JSON parsing issues will propagate to the caller. Ensure you handle or log them when embedding this function elsewhere.

**Example**

```bash
python - <<'PY'
from importlib.machinery import SourceFileLoader
crawler = SourceFileLoader("crawler", "Question 1").load_module()

crawler.action(
    task="demo-task",
    urls=["https://jsonplaceholder.typicode.com/posts/1/comments"]
)
print("Emails now stored in test.txt")
PY
```

### `divideUrL(urllist: list[str], thredNums: int) -> Iterator[list[str]]`

Generator that partitions a URL collection into roughly equal chunks suitable for distributing across worker threads.

- **Parameters**
  - `urllist`: The complete list of URLs to fetch.
  - `thredNums`: Desired number of worker threads (must be ≥1 and ≤ `len(urllist)`).
- **Yields**: Each `yield` returns the next slice of URLs assigned to a worker.
- **Validation**: Raises a string-based error (`"线程数 > 抓取的url的总数..."`) if `thredNums` exceeds the URL count. Adjust before calling or wrap in `try/except`.
- **Distribution logic**: All but the final chunk share a uniform size of `avg_nums + yu // (thredNums - 1)`; the final chunk receives the remaining URLs.

**Example**

```bash
python - <<'PY'
from importlib.machinery import SourceFileLoader
crawler = SourceFileLoader("crawler", "Question 1").load_module()

urls = [f"https://jsonplaceholder.typicode.com/posts/{i}/comments" for i in range(1, 7)]
chunks = list(crawler.divideUrL(urls, thredNums=3))
print(chunks)
# [['.../1/comments', '.../2/comments'], ['.../3/comments', '.../4/comments'], ['.../5/comments', '.../6/comments']]
PY
```

### `caseForThreading(urls: list[str], thredNums: int) -> list[list[str]]`

Convenience wrapper that exhausts `divideUrL` and returns a concrete list of URL batches. This is the function the script uses to prepare work for each thread.

- **Parameters**
  - `urls`: The master list of endpoints to divide.
  - `thredNums`: Number of desired worker threads.
- **Returns**: A list in which each element is the chunk of URLs that will be assigned to a single thread.
- **Notes**: Callers can reuse the result multiple times (unlike the generator from `divideUrL`). It performs no additional validation beyond what `divideUrL` already enforces.

**Example**

```bash
python - <<'PY'
from importlib.machinery import SourceFileLoader
crawler = SourceFileLoader("crawler", "Question 1").load_module()

urls = [f"https://jsonplaceholder.typicode.com/posts/{i}/comments" for i in range(1, 5)]
thread_plan = crawler.caseForThreading(urls, thredNums=2)
for idx, chunk in enumerate(thread_plan, start=1):
    print(f"Thread {idx} will fetch {chunk}")
PY
```

## Extending the script

- **Custom endpoints**: Replace the `urllist` generation logic with your own source URLs before calling `caseForThreading`.
- **Thread count**: Tune `thredNums` based on API rate limits and your machine’s capabilities.
- **Output handling**: Swap the file-writing block inside `action` for a database insert, queue push, etc., to integrate with other systems.

These hooks give you a predictable entry point for composing more complex crawlers while keeping the original interview solution intact.
