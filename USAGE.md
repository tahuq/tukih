# tukih usage

tukih exists because rel escape on file paths kept going wrong in our scripts.

```sh
python -m tukih sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
