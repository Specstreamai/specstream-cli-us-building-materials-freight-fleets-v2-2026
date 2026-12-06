# US Building Materials Freight Fleets v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Freight and Commercial Fleet v2 Directory** (313,453 total rows across USDOT freight carrier and commercial fleet lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Building Materials Freight Fleets v2 2026"
```

## Sample Schema

Columns: `legal_name`, `dba_name`, `usdot`, `power_units`, `drivers`, `cargo_carried`, `hazmat`, `operation`, `city`, `state`, `last_update`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-freight-fleet-v2-lists
* All 16M+ buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
