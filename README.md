# buqek

This repository holds buqek, a dependency-free Python helper that makes escape summary on CSV files predictable.

buqek: compact csv utility for escape summary (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about escape summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/buqek/releases) and [wiki](https://github.com/fehoz/buqek/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and mixed line endings appear when files are concatenated.

## Install

```sh
pip install git+https://github.com/fehoz/buqek
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m buqek input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.
- Excel adds a BOM and may use semicolons in some locales.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
buqek: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
buqek: row 2: fix - mixed line endings appear when files are concatenated
buqek: row 3: ok - header names often differ only in case, spaces or punctuatio
buqek: row 4: warn - numeric-looking IDs lose leading zeros when opened in spread
buqek: row 5: ok - empty trailing columns change the field count per row
buqek: row 6: fix - Excel adds a BOM and may use semicolons in some locales
buqek: row 7: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
buqek: row 8: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
