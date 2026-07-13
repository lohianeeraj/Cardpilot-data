# CardPilot Data

A versioned, machine-readable catalog of credit-card reward programs for CardPilot.

## Repository layout

- `schema/reward-schema.json` — JSON Schema for each issuer data file.
- `data/*.json` — issuer-specific card and reward-rule records.

## Data conventions

Each issuer file validates against the schema and starts with an empty `cards` list. Add only source-backed rules, include a verification date and source URL, and prefer explicit conditions (merchant category, cap, minimum spend, exclusions, and effective dates) over prose-only descriptions.

Reward values are stored as reward units, with an optional `cashValueInr` when a reliable rupee valuation is available. This keeps points, miles, cashback, and vouchers distinguishable.

## Validation

Use any JSON Schema validator supporting Draft 2020-12. Files in `data/` reference the local schema with:

```json
"$schema": "../schema/reward-schema.json"
```

## Status

The repository is initialized with issuer placeholders for Axis, HDFC, SBI, ICICI, and American Express. Card records and reward rules are intentionally not populated until they can be verified against official program terms.
