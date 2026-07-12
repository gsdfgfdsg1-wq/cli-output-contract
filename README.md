# cli-output-contract

Validate CLI JSON output envelopes and error status semantics.

## Quick start

```bash
python cli_output_contract.py examples/valid.json
```

The tool accepts a JSON object with `items` or `records`, or a JSON array. Each record requires a non-empty `name`. It reports incomplete metadata, duplicate names, invalid records, and accidental sensitive-value fields without contacting external services.

```bash
python cli_output_contract.py examples/valid.json --output report.json
python -m unittest discover -s tests -v
```

## Examples

- `examples/valid.json`: valid input.
- `examples/duplicate.json`: duplicate-name warning.
- `examples/invalid.json`: missing required name error.

## License

MIT.
