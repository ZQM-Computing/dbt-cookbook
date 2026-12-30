# Installation and runtime prerequisites

## Current scope

The README documents dbt Core 1.12.6 and dbt-postgres 1.11.0. All four project examples remain design-only. Pattern 01 describes a DuckDB-first `dbt debug` workflow, but the dbt-duckdb adapter version and expected output are not verified. There is no runtime-validated quickstart.

## Isolated environment for the documented Postgres adapter

Python 3.11+ and a disposable PostgreSQL database are required for the Postgres path. Install the exact documented adapter pair in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "dbt-core==1.12.6" "dbt-postgres==1.11.0"
dbt --version
```

Windows PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "dbt-core==1.12.6" "dbt-postgres==1.11.0"
dbt --version
```

For the DuckDB-first path, install a dbt-duckdb adapter only after its version is pinned and compatibility with the documented dbt Core version is verified. Do not assume its version or install it as an unbounded dependency.

## Profile and credentials

Keep `profiles.yml` outside the repository or use a local untracked configuration. Never commit passwords. Use a disposable database/schema. Do not modify `pg_hba.conf` or bypass database authentication to make a sample work.

**Status: documented Postgres adapter install path provided; DuckDB adapter and all project examples remain unverified.**
