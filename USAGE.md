# Using liroj-secret-map

This usage guide shows how to run liroj-secret-map on JSON Web Tokens, from a one-off secret map check to a step in a CI job.

```sh
python -m liroj-secret-map sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
