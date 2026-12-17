# Awesome-Database-Command-Line-Interface

## Top Database Command-Line Interface Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Database CLI Clients, Interactive TUI Shells, Schema Migrations & Cloud Database Automation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Command-Line Interfaces (CLIs)**. These tools streamline database provisioning, interactive querying with syntax highlighting and auto-completion, branching, schema migrations, local development workflows, and infrastructure-as-code automation directly from the terminal.



**Examples** include MongoDB Atlas CLI, Supabase CLI, PlanetScale CLI, Neon CLI, Cockroach CLI, AWS CLI, Terraform CLI, Pulumi CLI, Vercel CLI, and Fly CLI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for terminal-based querying, multi-database TUIs, interactive SQL/NoSQL shells, and CLI migration tools — ideal for developers, DBAs, DevOps engineers, and power users living in the terminal.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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





## Open-Source GitHub Projects



- **[usql](https://github.com)**  

  Universal command-line interface for PostgreSQL, MySQL, Oracle Database, SQLite3, Microsoft SQL Server, and dozens of other databases modeled after `psql`.



- **[pgcli](https://github.com)**  

  Modern command-line interface for PostgreSQL featuring context-sensitive auto-completion, syntax highlighting, multi-line editing, and smart formatting.



- **[mycli](https://github.com)**  

  Terminal client for MySQL, MariaDB, and Percona with intelligent auto-completion, syntax highlighting, and pretty-printed tabular output.



- **[litecli](https://github.com)**  

  Command-line client for SQLite databases offering auto-completion, syntax highlighting, and saved query favorites built on the `dbcli` framework.



- **[iredis](https://github.com)**  

  Terminal client for Redis with command auto-completion, inline documentation hints, syntax highlighting, and friendly response formatting.



- **[mongosh (MongoDB Shell)](https://github.com)**  

  Official open-source JavaScript and Node.js REPL environment for interacting with MongoDB deployments, running aggregations, and scripting administrative tasks.



- **[DuckDB CLI](https://github.com)**  

  Zero-dependency, single-binary interactive command-line shell for running blazing-fast analytical SQL queries directly on Parquet, CSV, JSON, and remote S3 files.



- **[SQLite CLI (`sqlite3`)](https://github.com)**  

  Ubiquitous, lightweight command-line shell for querying, inspecting, importing/exporting, and administering embedded SQLite databases.



- **[gobang](https://github.com)**  

  Cross-platform Terminal User Interface (TUI) database management tool written in Rust supporting MySQL, PostgreSQL, and SQLite.



- **[lazysql](https://github.com)**  

  Cross-platform TUI database management application written in Go featuring vim-like keybindings, multi-tab SQL editors, and support for Postgres, MySQL, SQLite, and MSSQL.



- **[Harlequin](https://github.com)**  

  Fast, extensible SQL IDE for your terminal built with Textual, supporting DuckDB, SQLite, PostgreSQL, MySQL, Snowflake, and BigQuery with an integrated data catalog.



- **[rainfrog](https://github.com)**  

  Lightweight, vim-inspired database management TUI written in Rust for PostgreSQL, MySQL, and SQLite with query history and table browsing.



- **[dblab](https://github.com)**  

  Interactive terminal-based client for PostgreSQL, MySQL, and SQLite written in Go with keyboard-driven table navigation and query execution.



- **[ClickHouse Client (`clickhouse-client`)](https://github.com)**  

  Native interactive command-line client for ClickHouse featuring multi-line query editing, real-time progress bars, syntax highlighting, and local file querying (`clickhouse-local`).



- **[Atlas CLI (Ariga)](https://github.com)**  

  Modern open-source database schema-as-code CLI for inspecting, diffing, planning, and applying declarative schema migrations across major SQL databases.



- **[Dbmate](https://github.com)**  

  Lightweight, framework-agnostic database migration CLI written in Go supporting PostgreSQL, MySQL, SQLite, and ClickHouse using plain SQL files.



- **[Flyway CLI](https://github.com)**  

  Widely adopted open-source database migration and version control CLI supporting versioned SQL and Java-based migrations across over 20 database engines.



- **[Liquibase CLI](https://github.com)**  

  Open-source database schema change management CLI enabling tracked, versioned, and rollback-capable deployments via SQL, XML, YAML, or JSON changelogs.



- **[golang-migrate](https://github.com)**  

  Standalone CLI and Go library for running sequential up/down database migrations across PostgreSQL, MySQL, MongoDB, Cassandra, CockroachDB, and Neo4j.



- **[OpenTofu CLI](https://github.com)**  

  Open-source, community-driven fork of Terraform managed by the Linux Foundation for declaratively provisioning and managing cloud databases via CLI.



### Additional Strong Open-Source Options



- **[mssql-cli](https://github.com)** — Interactive command-line query tool for Microsoft SQL Server with auto-completion and syntax highlighting.

- **[cqlsh (Apache Cassandra)](https://github.com)** — Official Python-based command-line shell for executing Cassandra Query Language (CQL) commands.

- **[cypher-shell (Neo4j)](https://github.com)** — Command-line tool for executing Cypher queries and administrative commands against Neo4j graph databases.

- **[redis-cli](https://github.com)** — Built-in command-line utility for sending commands, monitoring latency, and inspecting keys on Redis and Valkey servers.

- **[pspg](https://github.com)** — Specialized Unix pager designed specifically for viewing wide tabular outputs from `psql`, `mysql`, and `sqlite3`.



**Frameworks for building custom systems**: Combine **usql** or **pgcli** with **pspg** (tabular pager), **Atlas** or **Dbmate** (declarative schema migrations), and **OpenTofu** (infrastructure provisioning) for a complete, 100% open-source terminal-first database workflow.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Production database CLI commands (especially destructive DDL/DML queries and schema migrations) should always be tested in staging environments with verified backups.

- Store database credentials securely using environment variables, OS keychains, or secret managers rather than passing plain-text passwords in CLI flags.



---
