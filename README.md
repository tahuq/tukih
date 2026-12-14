# tukih

tukih exists because rel escape on file paths kept going wrong in our scripts.

Rel escape checks for file paths (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/tukih/releases)
- [Wiki](https://github.com/tahuq/tukih/wiki)

## The problem

What goes wrong in practice: case-insensitive file systems make Readme.md and README.md collide; and separately, symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/tukih
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Path length limits differ between systems and APIs.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Path length limits differ between systems and APIs. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one.

## Example run

```
[OK] tukih path=1 case-insensitive file systems make Readme.md and README.md c
[WARN] tukih path=2 symlinks can make two different paths point to one file
[OK] tukih path=3 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] tukih path=4 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
