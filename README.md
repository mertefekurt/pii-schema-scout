# pii-schema-scout

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check pii-schema-scout`. This repository is archived.

Find privacy-sensitive fields in schemas, exports, and data dictionaries.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `government-id-field` | high | Government identifier field detected | Require privacy review, masking, and access controls |
| `contact-pii-field` | medium | Direct contact or identity field detected | Confirm purpose, retention, and minimization requirements |
| `location-field` | low | Location-like field detected | Check whether location precision is necessary |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/pii-schema-scout.git
cd pii-schema-scout
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
customer_email, phone_number, ssn, billing_address
```

```bash
pii-schema-scout examples/sample.txt
```

```text
# pii-schema-scout report

Risk level: **medium**
Risk score: `5`
Records scanned: `1`

## Findings

- **high** `government-id-field` in `line:1`: government identifier field detected
  Recommendation: Require privacy review, masking, and access controls.
```

A record that passes every check looks like this:

```text
account_id, plan_name, created_at, region_code
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/pii_schema_scout/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
