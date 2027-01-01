**EN** | [RU](spec.ru.md)

# 001 — sqlmesh-kestra-starrocks deployment

- Status: draft
- Created: 2026-12-25
- Owner: repository owner
- Related: [architecture](../../docs/architecture.md), [deployment runbook](../../docs/runbooks/deploy.md); milestone M3 of the parent's `docs/ROADMAP.md`

## Why

The README of this repository promises: "Standalone deployment with SQLMesh, Kestra, and StarRocks over Iceberg."
Nothing is deployable yet. This spec defines what "deployed" means for this setup before any
technology detail is fixed, and collects what the README leaves open.

## Users and scenarios

### S1 — Deploy from a clean clone (P1)

As an engineer who cloned only this repository, I want one command that deploys the setup and
shows where everything is, so that I do not need the parent project.

Acceptance:
- Given a filled `.env`, when I run `make run`, then the setup is deployed and
  `scripts/run/index.html` opens with the service URLs.

### S2 — Same data, same answers (P1)

As an analyst, I want the datasets and metrics of this setup to match the local core, so that
setups can be compared.

Acceptance:
- Given the same source data, when the pipeline has run, then the served datasets pass the
  same data contracts as in the local core.
- The raw tables follow the contract of the shared core, and the models come from its dbt package
  (submodule `core/`, parent ADR-0009).

### S3 — Tear down (P1)

As the owner, I want one command that removes the deployment.

## Requirements

- **FR-001** The setup deploys the stack named in its README.
- **FR-002** It runs when cloned alone: `make run` is the entry point and generates
  `scripts/run/index.html`.
- **FR-003** Settings come from `.env` without defaults; secrets never enter the repository.
- **FR-004** The served datasets are validated against the shared data contracts.
- **FR-005** One command tears the deployment down.
- **FR-006** Loads and builds are Kestra flows; the orchestrator holds no business logic (parent ADR-0004).
- **FR-007** The setup runs the models of the shared core; the tool is an open question below. A model written only for this setup needs a decision of the owner (parent ADR-0010).

## Out of scope

- The shared core itself (data model, contracts, metric definitions): the repository [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core).
- Production concerns: high availability, backups, fine-grained access control.

## Open questions

- [NEEDS CLARIFICATION: How the models of the core run on StarRocks. SQLMesh 0.237.0 rejects a dbt project whose target is StarRocks (source read on 2027-01-01); the options are in parent ADR-0010, recommended is dbt with `dbt-starrocks`, without SQLMesh.]
- [NEEDS CLARIFICATION: Who writes the Iceberg tables: StarRocks itself, Spark or another loader (parent question 15).]
- [NEEDS CLARIFICATION: The Iceberg catalog and storage (parent question 15).]
- [NEEDS CLARIFICATION: Which tables the build creates: native StarRocks tables or Iceberg tables.]
- [NEEDS CLARIFICATION: The deployment target: one machine with Compose, or a cluster (parent question 15).]
- [NEEDS CLARIFICATION: Whether the SQL of the shared core runs on StarRocks: it was checked on DuckDB and ClickHouse only.]
- [NEEDS CLARIFICATION: Broker, semantic layer and BI: the README names none.]
- [NEEDS CLARIFICATION: Contracts of the served marts. FR-004 needs them; the core covers only the raw tables (parent question 17).]

## Done when

- [ ] From a clean clone, `make init`, `make doctor` and `make run` succeed.
- [ ] Every URL on the run page answers.
- [ ] The served datasets pass the shared data contracts.
- [ ] The teardown leaves nothing running.
- [ ] The deployment runbook contains only commands that were run.

**EN** | [RU](spec.ru.md)
