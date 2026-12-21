<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
    <img alt="CoordinatorDB" src="assets/logo-light.png" width="520">
  </picture>
</p>

<h3 align="center">
  High-performance columnar SQL database for trillions of rows — one single file, minimal RAM
</h3>

<p align="center">
  <a href="https://github.com/coordinatordb/coordinatordb/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/coordinatordb/coordinatordb/release.yml?style=flat-square&label=build" alt="Build Status"></a>
  <a href="https://coordinatordb.com"><img src="https://img.shields.io/badge/docs-coordinatordb.com-0A66C2?style=flat-square" alt="Documentation"></a>
  <a href="https://github.com/coordinatordb/coordinatordb/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Elastic%202.0-0A66C2?style=flat-square" alt="Elastic License 2.0"></a>
  <a href="https://github.com/coordinatordb/coordinatordb/releases"><img src="https://img.shields.io/github/v/release/coordinatordb/coordinatordb?style=flat-square&display_name=tag" alt="Latest Release"></a>
</p>

## Trillions of rows, one single file

**CoordinatorDB** is a **columnar SQL database** written in Rust, engineered to store and query **trillions of records** with sub-millisecond lookups and minimal RAM on modest hardware.

The entire database ships as **one executable file (`coordinator-db`)** — bundling the SQL engine, server, [native TCP](https://coordinatordb.com/docs/server/protocol) and [HTTP](https://coordinatordb.com/docs/server/http-api) APIs, [interactive CLI](https://coordinatordb.com/docs/clients/cli/overview), built-in [Browser Playground](https://coordinatordb.com/docs/server/playground), and offline [backup & PITR](https://coordinatordb.com/docs/operations/storage/backup-and-restore) tools.

## Benchmarks

CoordinatorDB delivers low-latency analytical SQL on 100,000,000 rows compared to DuckDB, PostgreSQL, and QuestDB (median end-to-end query latency; lower is better):

|                       | CoordinatorDB | DuckDB     | PostgreSQL | QuestDB |
| --------------------- | ------------- | ---------- | ---------- | ------- |
| point lookup          | **0.66 ms**   | 2.88 ms    | 1.84 ms    | 47.6 ms |
| key list lookup       | **0.92 ms**   | 3.74 ms    | 1.34 ms    | 139 ms  |
| key range aggregate   | **0.97 ms**   | 4.32 ms    | 2.63 ms    | 316 ms  |
| min / max aggregate   | **1.64 ms**   | 24.2 ms    | 8.57 s     | 1.67 s  |
| keyset pagination     | **2.29 ms**   | 5.76 ms    | 2.70 ms    | 876 ms  |
| reverse key limit     | **2.79 ms**   | 18.4 ms    | 4.67 ms    | 14.5 s  |
| window running total  | **6.16 ms**   | 35.5 ms    | 110 ms     | 555 ms  |
| order & limit (top 20)| **21.8 ms**   | 62.8 ms    | 9.52 s     | 2.27 s  |
| filtered aggregate    | **22.8 ms**   | 96.8 ms    | 8.92 s     | 1.61 s  |
| full scan aggregate   | **23.9 ms**   | 67.1 ms    | 7.79 s     | 528 ms  |
| group by              | **27.8 ms**   | 111 ms     | 10.6 s     | 1.15 s  |
| time aggregate (daily)| **34.7 ms**   | 248 ms     | 10.3 s     | 2.20 s  |
| reused CTE            | **37.1 ms**   | 179 ms     | 9.68 s     | 2.97 s  |
| join + aggregate      | **40.8 ms**   | 104 ms     | 10.6 s     | 6.35 s  |
| CTE aggregate         | **54.8 ms**   | 279 ms     | 11.3 s     | 1.95 s  |
| multi-key group by    | **117 ms**    | 408 ms     | 11.8 s     | 2.22 s  |
| window rank           | 670 ms        | **264 ms** | 9.47 s     | 4.51 s  |
| window moving average | 3.84 s        | **2.18 s** | 18.4 s     | 21.2 s  |

Source code and runner for the benchmark [here](https://github.com/coordinatordb/coordinatordb/blob/main/benchmarks/README.md). Results are medians over 5 runs after 1 validation warmup on 100,000,000 rows, collected on an Apple M2 Pro (12-core, 16 GiB RAM, macOS) comparing CoordinatorDB 0.1.17, DuckDB 2.0.1, PostgreSQL 17.11, and QuestDB 8.2.3.

## Highlights

- **Vectorized engine & minimal RAM** — Parallel columnar block execution with strict memory budgets and [automatic disk spilling](https://coordinatordb.com/docs/operations/performance/out-of-memory) keeps heavy analytical queries fast and OOM-free.
- **Single binary** — One `coordinator-db` executable for server, [CLI](https://coordinatordb.com/docs/clients/cli/overview), [HTTP API](https://coordinatordb.com/docs/server/http-api), [native TCP/TLS](https://coordinatordb.com/docs/server/protocol), and [Browser Playground](https://coordinatordb.com/docs/server/playground).
- **Analytics, full-text & vector search in one SQL query** — [`MergeColumns`](https://coordinatordb.com/docs/sql/table-engines) and `Memory` engines with skipping indexes (`minmax`, `set`, Bloom), native **BM25 full-text search** (`bm25()`), **HNSW vector search** (`Float16`, `QBit`), and [hybrid search](https://coordinatordb.com/docs/guides/vector-search/hybrid-search) (`rrf_score()`).
- **Cloud-tiered & direct file queries** — Store cold partitions on **AWS S3, Cloudflare R2, or S3-compatible storage** ([Disks & Storage Policies](https://coordinatordb.com/docs/operations/storage/disks-and-policies)), and query or export Parquet, Arrow IPC, CSV, TSV, JSON Lines, Protobuf, MessagePack, and NumPy directly via `file()`, `url()`, `s3()`, and `r2()` ([Import & Export](https://coordinatordb.com/docs/data/overview)).
- **Horizontal clustering & ACID transactions** — Sharded, replicated clusters with an embedded **Raft metastore** and distributed queries ([Cluster & High Availability](https://coordinatordb.com/docs/cluster/overview)), MVCC Snapshot Isolation transactions, RBAC, native TLS, and [offline backup & PITR](https://coordinatordb.com/docs/operations/storage/backup-and-restore).

## Quick Start

Download the single `coordinator-db` binary (macOS & Linux), run the multi-arch Docker image (Linux, macOS & [Windows](https://coordinatordb.com/docs/get-started/installation/windows)), deploy on [Kubernetes with Helm](https://github.com/coordinatordb/coordinatordb-helm), or install via [Homebrew](https://github.com/coordinatordb/homebrew-tap):

```bash
# Single binary (macOS & Linux)
curl -fsSL https://coordinatordb.com/install | bash
./coordinator-db serve --path ./my-db

# Docker (Docker Hub or ghcr.io/coordinatordb/coordinatordb:latest)
docker run -d -p 127.0.0.1:24700:24700 -v coordinatordb-data:/var/lib/coordinatordb coordinatordb/coordinatordb:latest

# Kubernetes (Helm)
helm install coordinatordb oci://ghcr.io/coordinatordb/charts/coordinatordb --namespace coordinatordb --create-namespace

# Homebrew (macOS & Linux)
brew install coordinatordb/tap/coordinatordb
coordinator-db serve --path ./my-db
```

Query files or tables right away:

```sql
SELECT * FROM file('exports/orders_2026_*.parquet') LIMIT 10;
```

### AI Coding Agents (Skills & Docs MCP)

Equip Claude Code, Cursor, Codex, or Copilot with [Agent Skills](https://github.com/coordinatordb/agent-skills) and live documentation search via our read-only [MCP Server](https://coordinatordb.com/docs/ai/coordinator-mcp-server):

```bash
# Install Agent Skills
npx skills add coordinatordb/agent-skills

# Connect Docs MCP (Claude Code — or use https://mcp.coordinatordb.com/mcp in Cursor/Codex/VS Code)
claude mcp add --transport http coordinatordb-docs https://mcp.coordinatordb.com/mcp
```

## Repositories & Links

- **[coordinatordb/coordinatordb](https://github.com/coordinatordb/coordinatordb)** — Core columnar SQL database engine, server, CLI, and embedded Playground
- **[coordinatordb/coordinatordb-go](https://github.com/coordinatordb/coordinatordb-go)** — Native Go 1.21+ client and `database/sql` driver (zero external dependencies)
- **[coordinatordb/coordinatordb-js](https://github.com/coordinatordb/coordinatordb-js)** — JavaScript & TypeScript client (`@coordinatordb/client`) for Node.js 18+, browsers, Workers, Bun, and Deno
- **[coordinatordb/coordinatordb-rs](https://github.com/coordinatordb/coordinatordb-rs)** — Async Rust client (`coordinatordb`) on Tokio, Hyper, and Rustls
- **[coordinatordb/coordinatordb-jdbc](https://github.com/coordinatordb/coordinatordb-jdbc)** — Single-JAR JDBC 4.2 driver for Java 11+, DataGrip, DBeaver, and BI tools
- **[coordinatordb/coordinatordb-helm](https://github.com/coordinatordb/coordinatordb-helm)** — Helm charts for deploying CoordinatorDB on Kubernetes (standalone & multi-shard Raft clusters)
- **[coordinatordb/homebrew-tap](https://github.com/coordinatordb/homebrew-tap)** — Homebrew tap (`brew install coordinatordb/tap/coordinatordb`) for macOS & Linux
- **[coordinatordb/agent-skills](https://github.com/coordinatordb/agent-skills)** — Agent Skills and plugins for Claude Code, Cursor, Codex, and Copilot
- **[Documentation](https://coordinatordb.com/docs/overview)** — [Installation](https://coordinatordb.com/docs/get-started/installation) · [Quickstart](https://coordinatordb.com/docs/get-started/quickstart) · [SQL Reference](https://coordinatordb.com/docs/sql/introduction) · [Import & Export](https://coordinatordb.com/docs/data/overview) · [Operations](https://coordinatordb.com/docs/operations/overview)
- **[Architecture](https://coordinatordb.com/docs/dev/architecture)** · **[Benchmarks](https://coordinatordb.com/docs/dev/benchmarks)** · **[Changelog](https://coordinatordb.com/docs/changelog)** · **[Website](https://coordinatordb.com)**
