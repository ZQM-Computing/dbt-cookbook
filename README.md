# dbt Cookbook — model, test, and document analytical SQL transformations

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **dbt cookbook** for SQL transformations, models, and tests on Postgres. Patterns are drawn from the ZQM fleet's dbt Core 1.12.6 + dbt-postgres 1.11.0 installs, where the Postgres profile won and demo models passed 3/3 tests. It is intended for Analytics engineers who transform warehouse tables with versioned SQL. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — four design-stage repository examples; none has a repository-level runtime test. The historical fleet demo's 3/3 model-test result is separate evidence and does not validate these cookbook examples. This repository has no GitHub Actions workflow; its local layout test checks files, license text, and documented paths only.

**What this repository is:** dbt patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. No repository-specific CI workflow is configured; run the local layout test explicitly. Neither that test nor the historical fleet demo establishes production readiness or validates all four documented patterns.

## Who this is for

Analytics engineers who transform warehouse tables with versioned SQL.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- dbt Core 1.12.6 + dbt-postgres 1.11.0
- Postgres with a demo schema, or DuckDB for the default target (see pattern 01)
- Bash or PowerShell

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four project examples remain design-only, and the repository has no GitHub Actions workflow. Pattern 01 documents a DuckDB-first `dbt debug` command, but the dbt-duckdb adapter version and exact output remain unverified. Review [pattern 01](examples/01-project-setup/README.md) before trying it in a disposable project. Preserve the existing warning that `python -m dbt` is invalid and that BOM-less UTF-8 files are required for the documented PowerShell/Postgres path. Do not point the Postgres target at a shared database or modify `pg_hba.conf` to bypass authentication. No runtime-validated quickstart is established.

## Examples / Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-project-setup](examples/01-project-setup/README.md) | Written (design-only) | Initializing a dbt project and a Postgres profile |
| 02 | [02-models](examples/02-models/README.md) | Written (design-only) | Staging, intermediate, and mart models |
| 03 | [03-tests](examples/03-tests/README.md) | Written (design-only) | Generic and singular tests, run in CI shape |
| 04 | [04-postgres-profile](examples/04-postgres-profile/README.md) | Written (design-only) | The fleet's Postgres profile pattern, including the demo models |

## Repository layout

```text
dbt-cookbook/
├── examples/01-project-setup/    # DuckDB-first profiles
├── examples/02-models/           # staging, intermediate, mart
├── examples/03-tests/            # generic + singular tests, CI shape
├── examples/04-postgres-profile/ # fleet Postgres profile + checklist
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: complete (all 4 patterns, design-only).
- Next: gate-3 runtime validation against the fleet's dbt installs.

## Validation

There is no GitHub Actions workflow. The local `tests/test_repo_layout.py` checks that README/LICENSE files exist, that the license contains the full MIT grant/warranty text, and that documented example paths exist. It does not install dbt, run `dbt debug`, compile models, execute tests, connect to Postgres/DuckDB, or validate adapter compatibility. The historical fleet demo's 3/3 model tests are separate evidence and do not validate these repository examples.

## Coordinate reference systems and spatial semantics

The documented first pattern creates project/profile scaffolding only; it does not process spatial data. No CRS, SRID, coordinate order, or units are established by the repository's first pattern. Any future spatial models must explicitly document source geometry types, CRS/SRID, axis order, units, transformations, validity rules, and null/empty geometry behavior. SQL model success is not proof of spatial correctness.

## Data provenance and licensing

Pattern 01 has no synthetic or real dataset; models/seeds are deferred to pattern 02. The fleet demo and its test counts are historical context, not repository fixture data. Future models should preserve source, license, snapshot/as-of time, raw identifiers, transformation lineage, and quality checks. Repository code is MIT-licensed; dbt, adapters, database engines, and source datasets retain their own terms.

## Performance and operational limits

No repository-level model execution or query benchmark is established. The README's historical 3/3 model test result is not evidence for these examples. Query plans, incremental materialization behavior, warehouse concurrency, data freshness, and large-table performance remain untested. Profile representative data and inspect generated SQL and query plans before scheduling production runs.

## Security

The DuckDB target is the documented default; the Postgres target is a gated variant because the fleet's Postgres authentication is not uniformly available. Use environment-managed credentials and least-privilege database roles. Never commit populated `profiles.yml`, passwords, tokens, or connection strings. Preserve the BOM-less UTF-8 requirement for the documented Windows/Postgres workflow. Do not edit database authentication policy as an example-side workaround. Review compiled SQL and logs for sensitive values.

## Relationships

- **Destination patterns:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) and [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) cover database layers; neither runtime path is validated by this repository.
- **Ingestion:** [dlt cookbook](https://github.com/ZQM-Computing/dlt-cookbook) documents Python ELT loading; this is a separate upstream workflow.
- **Orchestration:** [Prefect cookbook](https://github.com/ZQM-Computing/prefect-cookbook) covers scheduling patterns; no deployment relationship is established.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### More from this series

- [dlt-cookbook](https://github.com/ZQM-Computing/dlt-cookbook) — ELT pipelines from Python into Postgres and DuckDB
- [prefect-cookbook](https://github.com/ZQM-Computing/prefect-cookbook) — Workflow orchestration, schedules, and deployments
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

## Maintenance

Maintained independently by ZQM Computing. The documented fleet versions are dbt Core 1.12.6 and dbt-postgres 1.11.0; the dbt-duckdb adapter version remains unconfirmed. There is no Actions workflow. Run the local layout test explicitly and retain the design-only status until the exact DuckDB and Postgres profiles are exercised on disposable targets.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). dbt, adapters, database engines, and datasets retain their own terms.
