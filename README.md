# bokoh

bokoh validates file paths for trailing dot and reports problems in a stable, sortable format.

Trailing dot checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about trailing dot
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/bokoh/releases) and [wiki](https://github.com/tahuq/bokoh/wiki)

## The problem

Reserved names like CON and NUL cannot be files on Windows. That alone justifies a check. Add the fact that Unicode file names may be stored in NFC or NFD depending on the OS.

## Quick start

```sh
python -m bokoh sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Windows accepts both slashes but some APIs only one.
- Path length limits differ between systems and APIs.
- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/bokoh
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file.

## Example run

```
[FIXABLE] bokoh path=1 reserved names like CON and NUL cannot be files on Windows
[WARN] bokoh path=2 Unicode file names may be stored in NFC or NFD depending on 
[OK] bokoh path=3 Windows accepts both slashes but some APIs only one
[WARN] bokoh path=4 path length limits differ between systems and APIs
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bokoh only handles trailing dot for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
