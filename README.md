# cemim

cemim exists because zip64 check on archives kept going wrong in our scripts.

Zip64 check checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/cemim/releases) and [wiki](https://github.com/tahuq/cemim/wiki)

## Quick start

```sh
python -m cemim sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, tar stores Unix permissions and owners that zip usually does not.

## Setup

```sh
pip install git+https://github.com/tahuq/cemim
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N entrys |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[WARN] cemim entry=1 the central directory at the end of a zip is the authoritati
[OK] cemim entry=2 tar stores Unix permissions and owners that zip usually does
[FIXABLE] cemim entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] cemim entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] cemim entry=5 a small archive can expand to a huge size (decompression bom
[FIXABLE] cemim entry=6 entries with ../ in the name can write outside the target di
[WARN] cemim entry=7 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
