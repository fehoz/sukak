# sukak

sukak grew out of a script I kept copying between projects to handle trigger report in SQL statements.

sukak: compact sql utility for trigger report (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about trigger report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/sukak/releases) and [wiki](https://github.com/fehoz/sukak/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/sukak
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sukak input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: string literals may contain semicolons, and keywords are case-insensitive but identifiers may not be.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- NULL comparisons need IS NULL, not =.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters.

## Example report

```
sukak: statement 1: ok - string literals may contain semicolons
sukak: statement 2: fix - keywords are case-insensitive but identifiers may not be
sukak: statement 3: warn - a trailing semicolon is optional in some clients and require
sukak: statement 4: fix - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
