# Florida New Construction Permits 2026

Structured zero PII sample of commercial new construction building permits filed in Florida municipalities, including permit numbers, contractor or project labels, addresses, valuations, and municipal source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **970 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (970 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/commercial-permit-contractor-lists/new-construction-in-florida
* **Browse all slices in this family:** https://specstream.ai/data/commercial-permit-contractor-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "stripe" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `record_kind` | Verified field from SpecStream |
| `entity_name` | Verified field from SpecStream |
| `record_number` | Verified field from SpecStream |
| `category` | Verified field from SpecStream |
| `address` | Verified field from SpecStream |
| `city` | Verified field from SpecStream |
| `state_name` | Verified field from SpecStream |
| `issued_date` | Verified field from SpecStream |
| `valuation` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
