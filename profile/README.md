<div align="center">
  <img alt="CoordinatorDB logo" src="assets/logo.png" width="600">
</div>

<h3 align="center">Built for trillions of values. Plain SQL. The whole database in a single file.</h3>

<p align="center">
  <a href="https://github.com/coordinatordb/coordinatordb/actions/workflows/release.yml"><img src="https://github.com/coordinatordb/coordinatordb/actions/workflows/release.yml/badge.svg" alt="Release Workflow"></a>
  <a href="https://github.com/coordinatordb/coordinatordb/releases"><img src="https://img.shields.io/github/v/release/coordinatordb/coordinatordb?color=brightgreen&display_name=tag" alt="Latest Release"></a>
  <a href="https://coordinatordb.com/docs"><img src="https://img.shields.io/badge/docs-coordinatordb.com-blue" alt="Documentation"></a>
</p>

## Trillions of values, one single file

**CoordinatorDB** is a strongly typed columnar SQL database written in Rust, built to store and query **trillions of values** with fast analytical execution and predictable memory usage.

The **whole database ships in a single `coordinator-db` file** — bundling the database server, native TCP and HTTP interfaces, an interactive SQL console, offline backup and point-in-time recovery, and an embedded browser Playground. Rust applications can also embed the engine in process with no separate server to manage.

## Built for trillion-scale analytics and search

- **Trillions of values with predictable memory** — Parallel vectorized execution over typed column blocks and selection vectors with [automatic external spilling to disk](https://coordinatordb.com/docs/guides/performance/external-spilling) when memory budgets tighten.
- **The whole database in 1 file** — One self-contained `coordinator-db` executable covers server, [CLI](https://coordinatordb.com/docs/clients/cli), [HTTP](https://coordinatordb.com/docs/clients/http), [native TCP](https://coordinatordb.com/docs/operations/server/wire-protocol), embedded [browser Playground](https://coordinatordb.com/docs/clients/playground), and offline backup/restore — plus an [embedded Rust library](https://coordinatordb.com/docs/clients/rust-api) and public [MCP Documentation Server](https://coordinatordb.com/docs/clients/mcp).
- **Rich SQL dialect** — Correlated subqueries, CTEs, window functions, collations, and complex types (`Array`, `Map`, `Tuple`, `Nested`, `JSON`, `Dynamic`, `Variant`).
- **Reads and writes any data** — Query local files, globs, and remote HTTP(S) URLs directly via `file()` and `url()` across [CSV](https://coordinatordb.com/docs/data/formats/csv), [TSV](https://coordinatordb.com/docs/data/formats/tsv), [Parquet](https://coordinatordb.com/docs/data/formats/parquet), [JSON Lines](https://coordinatordb.com/docs/data/formats/json-lines), [Apache Arrow IPC](https://coordinatordb.com/docs/data/formats/arrow), [Protocol Buffers](https://coordinatordb.com/docs/data/formats/protobuf), [MessagePack](https://coordinatordb.com/docs/data/formats/message-pack), and [NumPy](https://coordinatordb.com/docs/data/formats/numpy) with transparent gzip and Zstandard decompression.
- **Storage engines and built-in search** — [`MergeColumns`](https://coordinatordb.com/docs/storage/engines/mergecolumns) (sorted, compressed immutable column parts, projections, TTL, mutations) and [`Memory`](https://coordinatordb.com/docs/storage/engines/memory) (in-RAM with durable snapshots and `UNIQUE`/`FOREIGN KEY` constraints); skipping indexes (`minmax`, `set`, Bloom filter), [`full_text`](https://coordinatordb.com/docs/sql/indexes/full-text) inverted indexes with `bm25()`, [`vector_similarity`](https://coordinatordb.com/docs/sql/indexes/vector-similarity) HNSW indexes, and [hybrid search](https://coordinatordb.com/docs/guides/search/hybrid-search) with `rrf_score()`.
- **Production operations and security** — [RBAC roles](https://coordinatordb.com/docs/operations/server/rbac), [TLS](https://coordinatordb.com/docs/operations/server/tls), structured JSON Lines [logging](https://coordinatordb.com/docs/operations/logging), [memory and concurrency limits](https://coordinatordb.com/docs/operations/limits), and offline physical [backup and point-in-time recovery](https://coordinatordb.com/docs/operations/backup-and-restore).

## Single-file Quick Start

Download the single `coordinator-db` file on macOS or Linux:

```bash
curl -fsSL https://coordinatordb.com/install | bash && ./coordinator-db --version
```

Query files right away:

```sql
SELECT * FROM file('orders.csv.gz', 'csv_with_column_names');
SELECT * FROM file('exports/orders_2026_*.parquet');
```

## Repositories & Links

- **[coordinatordb/coordinatordb](https://github.com/coordinatordb/coordinatordb)** — Core columnar SQL database engine, server, CLI, and embedded Playground
- **[Documentation](https://coordinatordb.com/docs/overview)** — [Installation](https://coordinatordb.com/docs/get-started/installation) · [Quickstart](https://coordinatordb.com/docs/get-started/quickstart) · [SQL Reference](https://coordinatordb.com/docs/sql) · [Data Import & Export](https://coordinatordb.com/docs/data) · [Operations Manual](https://coordinatordb.com/docs/operations)
- **[Architecture](https://coordinatordb.com/docs/get-started/architecture)** · **[Changelog](https://coordinatordb.com/docs/changelog)** · **[Website](https://coordinatordb.com)**
