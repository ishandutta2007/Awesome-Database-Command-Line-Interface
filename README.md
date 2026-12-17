<div align="center">

![Awesome Database Command-Line Interface Banner](assets/banner.svg)

# 💻 Awesome Database Command-Line Interface (CLI)

### 🚀 Top Database Command-Line Interface Ecosystem — SQL/NoSQL CLIs, Interactive TUIs, Schema Migrations & Cloud Database Automation

<p>
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Database-Command-Line-Interface/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
<img src="https://img.shields.io/badge/Last%20Updated-December%202026-blue?style=flat-square" alt="Last Updated"/>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

---

**Curated List of SaaS Database Platforms & Open-Source GitHub CLI/TUI Projects**

This repository is a comprehensive, SEO-friendly directory of **database command-line interfaces (CLIs)**, **interactive terminal user interfaces (TUIs)**, **schema migration tools**, and **cloud database automation platforms**. Whether you are a backend developer, DBA, DevOps engineer, or data analyst, these tools streamline database provisioning, interactive SQL/NoSQL querying with syntax highlighting and auto-completion, database branching, and infrastructure-as-code (IaC) workflows directly from your terminal.

> 💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites or GitHub repositories.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global database management systems (DBMS) and cloud database market exceeds **$100 billion** annually and continues to expand rapidly alongside AI-driven application development and serverless architectures. The sector is **moderately fragmented**: hyperscalers like AWS dominate broad cloud infrastructure, while specialized developer-first SaaS platforms (such as MongoDB Atlas, Supabase, Neon, and Vercel) and open-source CLI/TUI tools thrive across distinct SQL, NoSQL, analytics, and schema-migration niches.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CLI (RDS & DynamoDB)](https://amazon.com)** | Unified command-line tool for provisioning, snapshotting, and managing Amazon RDS, Aurora, DynamoDB, ElastiCache, and DocumentDB resources across AWS regions. | RDS: ~$0.017/hr (~$12–$15/mo for `db.t3.micro`/`db.t4g.micro`). DynamoDB: $1.25/1M writes, $0.25/1M reads (On-Demand) or ~$0.47/mo per WCU. | RDS: 12-month free trial (750 hrs/mo `db.t3.micro`/`db.t4g.micro`, 20 GB SSD, 20 GB backup). DynamoDB: Always free 25 GB storage, 25 WCU, 25 RCU, 2.5M stream reads/mo. | ~$2.5T market cap (~$797.4B TTM revenue) |
| **[MongoDB Atlas CLI](https://mongodb.com)** | Official command-line interface built specifically for managing MongoDB Atlas cloud clusters, database users, network access, and local Atlas deployments from the terminal. | Flex tier: $8–$30/mo (~$0.011/hr); Dedicated (M10+): starts at ~$0.08/hr (~$58/mo). | Free forever (M0): 512 MB storage, shared RAM/vCPU, no automated backups. | ~$20B–$21B market cap (~$2.93B TTM revenue) |
| **[Supabase CLI](https://supabase.com)** | Command-line tool for managing Supabase projects, running the full local Supabase stack via Docker, generating TypeScript types, and pushing database migrations. | Pro plan: starts at $25/mo per organization (includes $10/mo compute credit). | Free forever: 2 active projects, 500 MB DB, 50,000 MAUs, 1 GB file storage, 5 GB egress; pauses after 1 week of inactivity. | $10.5B valuation |
| **[Vercel CLI](https://vercel.com)** | Command-line workflow tool for linking projects, pulling environment variables, and managing Vercel Postgres, KV (Redis), and Blob storage integrations. | Pro plan: starts at $20/mo per developer seat (includes $20/mo usage credit). | Free forever (Hobby, non-commercial): 100 GB bandwidth/mo, 1M CDN requests/mo, 1M serverless invocations/mo, 4 hrs active CPU, 1 GB Blob storage. | $9.3B valuation (~$500M–$700M ARR) |
| **[Terraform CLI](https://terraform.io)** | Infrastructure-as-code CLI for declaratively provisioning and managing cloud databases, roles, permissions, and network topologies across multi-cloud providers. | HCP Terraform Essentials: starts at $0.10 per managed resource/mo (Standard: $0.47/resource/mo). | Free forever: up to 500 managed resources, 1 concurrent run, remote state, VCS integration, private module registry. | $6.4B acquisition by IBM (~$600M–$650M TTM revenue) |
| **[Cockroach CLI (`cockroach`)](https://cockroachlabs.com)** | Built-in command-line client and cluster management tool for CockroachDB Cloud and self-hosted clusters, offering an interactive SQL shell, workload generators, and node diagnostics. | Standard (Provisioned): starts at $0.18/hr for 2 vCPUs (~$0.092/vCPU-hr). | Free forever (Basic): 50M Request Units (RUs) and 10 GiB storage per month, scales to zero. | $5B valuation |
| **[Neon CLI (`neonctl`)](https://neon.tech)** | Official command-line tool for managing Neon serverless Postgres projects, instant copy-on-write database branches, compute endpoints, and connection strings. | Launch plan: $0.106 per CU-hour compute, $0.35 per GB-month storage. | Free forever: 100 projects, 100 CU-hours/mo per project, 1 GB storage/project, 10 branches/project, 5 GB egress, 6-hr point-in-time restore. | ~$1B acquisition by Databricks (~$25M ARR) |
| **[Pulumi CLI](https://pulumi.com)** | Modern infrastructure-as-code CLI allowing engineers to provision and manage managed databases and schemas using general-purpose programming languages like TypeScript, Python, and Go. | Essentials plan: starts at $40/mo (includes 40 credits, up to 500 managed resources). | Free forever (Individual): 1 user, unlimited projects/stacks/resources, 500 deployment/workflow minutes per month. | ~$390M+ valuation ($99M total funding) |
| **[Fly CLI (`flyctl`)](https://fly.io)** | Command-line interface for deploying and managing Fly Postgres clusters, LiteFS distributed SQLite nodes, volume snapshots, and private WireGuard database tunnels. | Developer plan: $0/mo + usage (compute from ~$2.19/mo for 256MB shared CPU; storage $0.15/GB/mo). | $1 credit for 7 days without card; $5/mo usage allowance with card (up to 3 Machines, 1 Developer Postgres cluster). | ~$100M–$450M+ est. valuation (~$11M+ ARR) |
| **[PlanetScale CLI (`pscale`)](https://planetscale.com)** | CLI for managing PlanetScale serverless MySQL databases, creating non-blocking schema deploy requests, branching databases, and opening secure local proxy tunnels. | Single-node Postgres (`PS-5`): starts at $5/mo; HA Postgres from $15/mo; Vitess/MySQL from $39/mo. | Free Hobby tier retired; no free forever plan or free trial (paid plans start at $5/mo). | Private ($105M total funding, ~$10M–$15M est. ARR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[redis-cli (`redis/redis`)](https://github.com/redis/redis)** [![GitHub_Stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers)  
  Built-in command-line utility for sending commands, monitoring latency, and inspecting keys on Redis and compatible in-memory data stores.

- **[ClickHouse Client (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Native interactive command-line client for ClickHouse featuring multi-line query editing, real-time progress bars, syntax highlighting, and local file querying (`clickhouse-local`).

- **[DuckDB CLI (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Zero-dependency, single-binary interactive command-line shell for running blazing-fast analytical SQL queries directly on Parquet, CSV, JSON, and remote S3 files.

- **[OpenTofu CLI (`opentofu/opentofu`)](https://github.com/opentofu/opentofu)** [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers)  
  Open-source, community-driven fork of Terraform managed by the Linux Foundation for declaratively provisioning and managing cloud databases via CLI.

- **[golang-migrate (`golang-migrate/migrate`)](https://github.com/golang-migrate/migrate)** [![GitHub_Stars](https://img.shields.io/github/stars/golang-migrate/migrate?style=social&color=white)](https://github.com/golang-migrate/migrate/stargazers)  
  Standalone CLI and Go library for running sequential up/down database migrations across PostgreSQL, MySQL, MongoDB, Cassandra, CockroachDB, and Neo4j.

- **[sqlx-cli (`launchbadge/sqlx`)](https://github.com/launchbadge/sqlx)** [![GitHub_Stars](https://img.shields.io/github/stars/launchbadge/sqlx?style=social&color=white)](https://github.com/launchbadge/sqlx/stargazers)  
  Rust SQL toolkit CLI (`sqlx-cli`) for creating, dropping, and running compile-time checked database migrations across Postgres, MySQL, and SQLite.

- **[cypher-shell (`neo4j/neo4j`)](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Command-line tool for executing Cypher queries and administrative commands against Neo4j graph databases.

- **[pgcli (`dbcli/pgcli`)](https://github.com/dbcli/pgcli)** [![GitHub_Stars](https://img.shields.io/github/stars/dbcli/pgcli?style=social&color=white)](https://github.com/dbcli/pgcli/stargazers)  
  Modern command-line interface for PostgreSQL featuring context-sensitive auto-completion, syntax highlighting, multi-line editing, and smart formatting.

- **[mycli (`dbcli/mycli`)](https://github.com/dbcli/mycli)** [![GitHub_Stars](https://img.shields.io/github/stars/dbcli/mycli?style=social&color=white)](https://github.com/dbcli/mycli/stargazers)  
  Terminal client for MySQL, MariaDB, and Percona with intelligent auto-completion, syntax highlighting, and pretty-printed tabular output.

- **[SQLite CLI (`sqlite/sqlite`)](https://github.com/sqlite/sqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlite/sqlite?style=social&color=white)](https://github.com/sqlite/sqlite/stargazers)  
  Ubiquitous, lightweight command-line shell (`sqlite3`) for querying, inspecting, importing/exporting, and administering embedded SQLite databases.

- **[Flyway CLI (`flyway/flyway`)](https://github.com/flyway/flyway)** [![GitHub_Stars](https://img.shields.io/github/stars/flyway/flyway?style=social&color=white)](https://github.com/flyway/flyway/stargazers)  
  Widely adopted open-source database migration and version control CLI supporting versioned SQL and Java-based migrations across over 20 database engines.

- **[usql (`xo/usql`)](https://github.com/xo/usql)** [![GitHub_Stars](https://img.shields.io/github/stars/xo/usql?style=social&color=white)](https://github.com/xo/usql/stargazers)  
  Universal command-line interface for PostgreSQL, MySQL, Oracle Database, SQLite3, Microsoft SQL Server, and dozens of other databases modeled after `psql`.

- **[cqlsh (`apache/cassandra`)](https://github.com/apache/cassandra)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Official Python-based command-line shell for executing Cassandra Query Language (CQL) commands against Apache Cassandra clusters.

- **[Atlas CLI (`ariga/atlas`)](https://github.com/ariga/atlas)** [![GitHub_Stars](https://img.shields.io/github/stars/ariga/atlas?style=social&color=white)](https://github.com/ariga/atlas/stargazers)  
  Modern open-source database schema-as-code CLI for inspecting, diffing, planning, and applying declarative schema migrations across major SQL databases.

- **[Dbmate (`amacneil/dbmate`)](https://github.com/amacneil/dbmate)** [![GitHub_Stars](https://img.shields.io/github/stars/amacneil/dbmate?style=social&color=white)](https://github.com/amacneil/dbmate/stargazers)  
  Lightweight, framework-agnostic database migration CLI written in Go supporting PostgreSQL, MySQL, SQLite, and ClickHouse using plain SQL files.

- **[Harlequin (`tconbeer/harlequin`)](https://github.com/tconbeer/harlequin)** [![GitHub_Stars](https://img.shields.io/github/stars/tconbeer/harlequin?style=social&color=white)](https://github.com/tconbeer/harlequin/stargazers)  
  Fast, extensible SQL IDE for your terminal built with Textual, supporting DuckDB, SQLite, PostgreSQL, MySQL, Snowflake, and BigQuery with an integrated data catalog.

- **[Liquibase CLI (`liquibase/liquibase`)](https://github.com/liquibase/liquibase)** [![GitHub_Stars](https://img.shields.io/github/stars/liquibase/liquibase?style=social&color=white)](https://github.com/liquibase/liquibase/stargazers)  
  Open-source database schema change management CLI enabling tracked, versioned, and rollback-capable deployments via SQL, XML, YAML, or JSON changelogs.

- **[rainfrog (`achristmascarl/rainfrog`)](https://github.com/achristmascarl/rainfrog)** [![GitHub_Stars](https://img.shields.io/github/stars/achristmascarl/rainfrog?style=social&color=white)](https://github.com/achristmascarl/rainfrog/stargazers)  
  Lightweight, vim-inspired database management TUI written in Rust for PostgreSQL, MySQL, and SQLite with query history and table browsing.

- **[lazysql (`jorgerojas26/lazysql`)](https://github.com/jorgerojas26/lazysql)** [![GitHub_Stars](https://img.shields.io/github/stars/jorgerojas26/lazysql?style=social&color=white)](https://github.com/jorgerojas26/lazysql/stargazers)  
  Cross-platform TUI database management application written in Go featuring vim-like keybindings, multi-tab SQL editors, and support for Postgres, MySQL, SQLite, and MSSQL.

- **[tbls (`k1LoW/tbls`)](https://github.com/k1LoW/tbls)** [![GitHub_Stars](https://img.shields.io/github/stars/k1LoW/tbls?style=social&color=white)](https://github.com/k1LoW/tbls/stargazers)  
  CI-friendly CLI tool for documenting database schemas in Markdown, ER diagrams, and JSON across PostgreSQL, MySQL, SQLite, BigQuery, and Snowflake.

- **[gobang (`TaKO8Ki/gobang`)](https://github.com/TaKO8Ki/gobang)** [![GitHub_Stars](https://img.shields.io/github/stars/TaKO8Ki/gobang?style=social&color=white)](https://github.com/TaKO8Ki/gobang/stargazers)  
  Cross-platform Terminal User Interface (TUI) database management tool written in Rust supporting MySQL, PostgreSQL, and SQLite.

- **[litecli (`dbcli/litecli`)](https://github.com/dbcli/litecli)** [![GitHub_Stars](https://img.shields.io/github/stars/dbcli/litecli?style=social&color=white)](https://github.com/dbcli/litecli/stargazers)  
  Command-line client for SQLite databases offering auto-completion, syntax highlighting, and saved query favorites built on the `dbcli` framework.

- **[dblab (`danvergara/dblab`)](https://github.com/danvergara/dblab)** [![GitHub_Stars](https://img.shields.io/github/stars/danvergara/dblab?style=social&color=white)](https://github.com/danvergara/dblab/stargazers)  
  Interactive terminal-based client for PostgreSQL, MySQL, and SQLite written in Go with keyboard-driven table navigation and query execution.

- **[Tabiew (`shshemi/tabiew`)](https://github.com/shshemi/tabiew)** [![GitHub_Stars](https://img.shields.io/github/stars/shshemi/tabiew?style=social&color=white)](https://github.com/shshemi/tabiew/stargazers)  
  Lightweight terminal TUI application to view and query CSV, Parquet, JSON, and SQLite files using SQL directly in the terminal.

- **[iredis (`laixintao/iredis`)](https://github.com/laixintao/iredis)** [![GitHub_Stars](https://img.shields.io/github/stars/laixintao/iredis?style=social&color=white)](https://github.com/laixintao/iredis/stargazers)  
  Terminal client for Redis with command auto-completion, inline documentation hints, syntax highlighting, and friendly response formatting.

- **[pspg (`okbob/pspg`)](https://github.com/okbob/pspg)** [![GitHub_Stars](https://img.shields.io/github/stars/okbob/pspg?style=social&color=white)](https://github.com/okbob/pspg/stargazers)  
  Specialized Unix pager designed specifically for viewing wide tabular outputs from `psql`, `mysql`, and `sqlite3`.

- **[mssql-cli (`dbcli/mssql-cli`)](https://github.com/dbcli/mssql-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/dbcli/mssql-cli?style=social&color=white)](https://github.com/dbcli/mssql-cli/stargazers)  
  Interactive command-line query tool for Microsoft SQL Server with auto-completion and syntax highlighting.

- **[mongosh (`mongodb-js/mongosh`)](https://github.com/mongodb-js/mongosh)** [![GitHub_Stars](https://img.shields.io/github/stars/mongodb-js/mongosh?style=social&color=white)](https://github.com/mongodb-js/mongosh/stargazers)  
  Official open-source JavaScript and Node.js REPL environment for interacting with MongoDB deployments, running aggregations, and scripting administrative tasks.

> 🧩 **Frameworks for building custom systems**: Combine **usql** or **pgcli** with **pspg** (tabular pager), **Atlas** or **Dbmate** (declarative schema migrations), and **OpenTofu** (infrastructure provisioning) for a complete, 100% open-source terminal-first database workflow.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Production database CLI commands (especially destructive DDL/DML queries and schema migrations) should always be tested in staging environments with verified backups.
- Store database credentials securely using environment variables, OS keychains, or secret managers rather than passing plain-text passwords in CLI flags.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Command-Line-Interface&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Command-Line-Interface&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting and exploring **Awesome Database Command-Line Interface**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your team and fellow developers

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
