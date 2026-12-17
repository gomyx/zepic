# Using zepic

This usage guide shows how to run zepic on geographic coordinates, from a one-off point trace check to a step in a CI job.

```sh
python -m zepic sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
