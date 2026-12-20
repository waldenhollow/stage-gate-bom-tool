# Stage-Gate Launch + BOM Costing Tool

**A single-file, interactive tool showing how physical-product launches actually get run.**

Built by Zachary Walden — product manager who owned a $130M consumer-products portfolio and launched 200+ SKUs through stage-gate NPD at D'Addario & Co.

## What it does

**1. Stage-gate readiness** — six gates (Concept → Feasibility → Development → Validation → Launch readiness → Post-launch), each with the criterion that actually matters. Check gates out of sequence and the tool calls it out, because that's how launches blow up.

**2. BOM costing** — an editable bill of materials that rolls up live:
- Materials → labor/overhead → packaging → freight & duty = **landed COGS**
- **Gross margin by channel** (D2C vs. wholesale)
- **Target-cost check:** the maximum COGS your wholesale price can support at your target margin, and a plain verdict — meets target with headroom, or misses and by how much

## Run it

Open `index.html` in any modern browser. No build step, no dependencies, no server.

Your edits persist in your browser via `localStorage`. Nothing is sent anywhere. Pre-loaded numbers are clearly labeled sample data; hit **Reset to sample data** to restore them.

## Why this exists

Most portfolio projects show code. This one shows judgment: kill criteria before development, target costing before tooling, margin by channel before launch. It's the discipline behind 200+ shipped SKUs, distilled into one page.

## Tech

Vanilla HTML/CSS/JavaScript, single file, responsive, works offline.

## License

MIT — see `LICENSE`.
