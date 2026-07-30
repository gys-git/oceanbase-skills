---
name: seekdb
description: Overview skill for OceanBase SeekDB. Routes to the full SeekDB lifecycle — install or deploy on a target machine, manage deployments with obd seekdb, configure primary-standby HA and perform switchover or failover, build from source, look up documentation, use seekdb-cli for SQL/schema/vector operations, import CSV/Excel data, and query or export results. Use whenever users mention seekdb, pyseekdb, obd seekdb, SeekDB HA, "install seekdb", "build seekdb", "seekdb docs", "seekdb-cli", "import to seekdb", or "query seekdb".
compatibility: Each sub-skill and OBD workflow has its own platform requirements — see the linked SKILL.md or reference for details.
metadata:
  author: oceanbase
  version: "2.0"
---

# SeekDB

SeekDB is a lightweight OceanBase-compatible database that can run as a standalone server (Homebrew / Docker / yum / apt / Windows MSI), as an embedded Python module (`pyseekdb`), or as an OBD-managed deployment. It also supports primary-standby HA, vector search, hybrid search, and AI functions.

This is the entry point. Pick the sub-skill that matches the user's task.

## Skill Index

| Sub-skill | Use When |
|-----------|----------|
| [install](install/SKILL.md) | Install / deploy SeekDB on a target machine — Homebrew, Docker, yum, apt, Windows MSI, or pip embedded. |
| [OBD management](references/obd-management.md) | Manage SeekDB with `obd seekdb` — lifecycle, takeover, primary-standby, switchover, failover, or decouple. |
| [build](build/SKILL.md) | Build SeekDB binaries and packages from source — macOS, Linux, Android (cross), Windows, Python wheel. |
| [docs](docs/SKILL.md) | Look up SeekDB documentation (SQL syntax, vector/hybrid search, integrations, SDK APIs, deployment guides) via catalog-based search. |
| [cli](cli/SKILL.md) | Use `seekdb-cli` to interact with a SeekDB/OceanBase instance from the shell — SQL, schema exploration, table profiling, vector collections, AI models. |
| [importing](importing/SKILL.md) | Import CSV / Excel files into SeekDB, with optional column vectorization for semantic search. |
| [querying](querying/SKILL.md) | Query a SeekDB collection — scalar (metadata) search, hybrid (fulltext + semantic) search, export to CSV / Excel. |

## When to Use Which Sub-skill

| User says... | Go to |
|--------------|-------|
| "Install seekdb on my Mac / Linux / Windows" | [install](install/SKILL.md) |
| "I want to use seekdb from Python" | [install](install/SKILL.md) — pip embedded mode |
| "Deploy seekdb primary-standby with obd, do switchover/failover" | [OBD management](references/obd-management.md) |
| "Build seekdb from source" / "make a release rpm/deb/tgz/apk/installer" | [build](build/SKILL.md) |
| "How does seekdb's hybrid search / vector index / SQL function X work?" | [docs](docs/SKILL.md) |
| "Connect to seekdb from shell" / "run SQL via CLI" / "list tables" / "profile this table" | [cli](cli/SKILL.md) |
| "Import this CSV / Excel into seekdb" / "vectorize a column" | [importing](importing/SKILL.md) |
| "Search this collection" / "filter by metadata" / "export search results to Excel" | [querying](querying/SKILL.md) |

## Two Directions Under This Skill

The workflows split into three directions — pick by what the user wants to do:

- **Provisioning** (`install`, `build`) — get SeekDB running on a machine, or produce a build artifact.
- **OBD management** (`references/obd-management.md`) — manage lifecycle and primary-standby HA with `obd seekdb`.
- **Data plane** (`docs`, `cli`, `importing`, `querying`) — interact with a running SeekDB: look up documentation, run SQL, ingest data, search.

## Default Ports

| Port | Purpose |
|------|---------|
| 2881 | MySQL protocol |
| 2886 | HTTP / obshell |

## References

- OBD lifecycle and HA: [references/obd-management.md](references/obd-management.md)
- Product documentation: <https://www.oceanbase.ai/docs/seekdb-overview/>
- Software download center: <https://mirrors.oceanbase.com/oceanbase/community/stable/>
- Upstream ecology plugins (catalog source for `docs/`): <https://github.com/oceanbase/seekdb-ecology-plugins>
