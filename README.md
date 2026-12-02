# Lightweight CDP — live demo

Static site for the [lightweight CDP](https://github.com/KNMDeep/lightweight-cdp-dbt) project.
No backend: the dbt marts are exported to Parquet and queried **in the browser** via DuckDB-WASM.

- `index.html` — landing
- `query.html` — live SQL console (DuckDB-WASM over the Parquet exports in `data/`)
- `deck.html` — slide deck
- `lineage.html` — full dbt docs + DAG
- `data/*.parquet` — the warehouse, 48 tables (regenerate from the dbt project)

Hosted free on GitHub Pages.
