# nasev: CSV size checker

nasev is a small Python size checker for CSV files: it reads each row, reports what it finds, and exits with a clear status code.

## Install

```sh
pip install git+https://github.com/tahuq/nasev
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m nasev sample.csv
python -m nasev --json sample.csv > report.jsonl
```

From code:

```python
from main import run

code = run(["--json", "sample.csv"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--json` | print findings as one JSON object per line |
| `--exclude GLOB` | skip paths matching GLOB |
| `--jobs N` | check N files in parallel |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--quiet` | print nothing and only set the exit code |
| `--summary` | print only the totals line |
| `--stdin` | read from standard input |

## Exit codes

- 0: every row passed
- 1: at least one finding was reported
- 3: the input could not be read

## Why

Two details cause most bugs here. First, numeric-looking IDs lose leading zeros when opened in spreadsheets. Second, RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Empty trailing columns change the field count per row.
- Excel adds a BOM and may use semicolons in some locales.

## Example report

```
nasev: sample.csv:30: fix - numeric-looking IDs lose leading zeros when open
nasev: sample.csv:235: fix - RFC 4180 is followed loosely; quoted n
nasev: sample.csv:5: warn - header names often differ only in case, space
nasev: sample.csv:222: fix - empty trailing columns change the field count per row
nasev: sample.csv:366: ok - Excel adds a BOM and may use semicolons in some
nasev: sample.csv:8: fix - mixed line endings appear when files are conca
nasev: sample.csv:195: error - numeric-looking IDs lose leading zeros when
nasev: 7 rows checked, 2 need attention
```

## FAQ

**What about very large inputs?**
It streams one row at a time where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
If you already depend on one, use it. nasev is for scripts and CI jobs where one small file is easier to audit.

**Which versions are supported?**
Python 3.10 or newer; nothing else is required.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.


## Limitations

Locale-specific formats are detected but not converted.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, error, warn, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

Fixtures are tiny on purpose: one row per file, named after the problem it shows. Add a fixture for every bug you fix.

## Notes

Mixed line endings appear when files are concatenated, so nasev treats that case explicitly. Excel adds a BOM and may use semicolons in some locales; the report says which rule fired.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Line and column numbers are 1-based, like most editors.

## Changelog

- 0.4.0: added a baseline file.
- 0.1.0: initial version.

## Common mistakes

- Mixed line endings appear when files are concatenated; nasev flags it as `fix`.

## When not to use it

For one-off checks an editor plugin may be faster; nasev is built for scripts and CI.
