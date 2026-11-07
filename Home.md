# dbt_e-com_project Wiki

Production-style **dbt Fusion on Databricks** project: medallion (bronze → silver → gold)
retail sales pipeline with table-based audit logging, a quality-gated CI/CD pipeline
and Unity Catalog isolation between dev and prod.

## Documentation map

The canonical documentation lives in the repository under [`docs/`](https://github.com/iimgaurav/dbt_e-com_project/tree/main/docs):

| Topic | Document |
|---|---|
| Design rationale, layering, SCD2 | [ARCHITECTURE.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/docs/ARCHITECTURE.md) |
| Workflows, quality gate, secrets, required GitHub settings | [CI_CD.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/docs/CI_CD.md) |
| Secrets model, token handling, remediation history | [SECURITY.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/docs/SECURITY.md) |
| Expected test warnings on the dirty practice dataset | [DATA_QUALITY.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/docs/DATA_QUALITY.md) |
| Contribution workflow and dbt conventions | [CONTRIBUTING.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/CONTRIBUTING.md) |
| Vulnerability reporting | [SECURITY.md (root)](https://github.com/iimgaurav/dbt_e-com_project/blob/main/SECURITY.md) |

## Quick start

```bash
git clone https://github.com/iimgaurav/dbt_e-com_project.git
cd dbt_e-com_project
dbt deps --profiles-dir .
dbt build --profiles-dir . --target dev     # dev catalog: dbt.*
dbt build --profiles-dir . --target prod    # prod catalog: dbt_prod.* (CI does this on main)
```

Credentials come only from environment variables (`DATABRICKS_HOST`,
`DATABRICKS_HTTP_PATH`, `DATABRICKS_TOKEN`) — never from committed files.

## Pipeline at a glance

```
UC volume (CSV) → bronze stg_* → silver slv_* (+ quarantine) → gold dim_*/fct_* → BI
                                    ↘ observability views (audit log, idempotency)
```

- **Every model run** appends `start`/`end` rows to
  `<catalog>.observability.pipeline_step_log` with row counts and a stable
  content hash; `idempotency_check` proves re-runs are deterministic.
- **Baseline:** `102 total | 97 success | 5 warn | 0 error` — the 5 warnings are
  documented data-quality signals, and the CI quality gate fails on *any* error
  or a 6th warning.

## CI/CD

| Workflow | Trigger | Target |
|---|---|---|
| `dbt CI` (`dev build (PR)`) | every PR → `main` | dev catalog, full build + tests |
| `dbt Deploy` (`prod deploy`) | push → `main`, gated by the `production` environment (main only) | prod catalog |
| `CodeQL` | PR, push → `main`, weekly | code scanning (python, actions) |
| `Dependabot` | weekly (actions + pip) | dependency PRs |

`main` is protected by a ruleset: pull requests only, `dev build (PR)` must be
green, no force-pushes or deletions.

## Common tasks

- **Re-run a failed deploy** — Actions → `dbt Deploy` → *Re-run failed jobs*;
  dbt is idempotent, see the troubleshooting table in
  [CI_CD.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/docs/CI_CD.md).
- **Full-refresh rebuild in prod** — Actions → `dbt Deploy` → *Run workflow* →
  tick `full_refresh` (breaking; incremental models rebuild from scratch).
- **Raise the warning baseline** — change `EXPECTED_WARNINGS` in **both**
  workflows in the same PR and update
  [DATA_QUALITY.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/docs/DATA_QUALITY.md).
- **Add a model** — follow the layer naming (`stg_`/`slv_`/`dim_`/`fct_`), document
  it in `schema.yml`, add tests; see
  [CONTRIBUTING.md](https://github.com/iimgaurav/dbt_e-com_project/blob/main/CONTRIBUTING.md).
