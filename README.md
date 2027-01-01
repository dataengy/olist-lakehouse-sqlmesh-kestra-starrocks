**EN** | [RU](README.ru.md)

# Olist Lakehouse: sqlmesh-kestra-starrocks

Standalone deployment with SQLMesh, Kestra, and StarRocks over Iceberg.

This is a standalone setup repository: it must run when cloned alone, with its own `make run`
entry point and a generated `scripts/run/index.html`. It is also attached to the parent project
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse) as the git submodule `setups/sqlmesh-kestra-starrocks`.

**Status:** foundation. The repository holds a draft specification, an architecture page and a
deployment runbook stub; nothing is deployable yet. Everything marked *planned* describes the target.

## Stack

From the first paragraph above; "open" where it is silent and a specification has to decide.

| Capability | Technology |
|---|---|
| Orchestration | Kestra |
| Transformation | SQLMesh; it cannot run the dbt package of the shared core on StarRocks, the owner chooses an option (ADR-0010 in the parent) |
| Tables | Iceberg; who writes them, the catalog and the storage are open |
| Serving | StarRocks |
| Broker | open: the README is silent |
| Semantic layer and BI | open: the README is silent |
| Deployment target | open: the README says only "standalone" |

## Documents

| File | What it is |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Data path, C4 containers and deployment view |
| [docs/runbooks/deploy.md](docs/runbooks/deploy.md) | Deployment procedure: a stub, not verified |
| [specs/001-sqlmesh-kestra-starrocks-deployment/spec.md](specs/001-sqlmesh-kestra-starrocks-deployment/spec.md) | Draft specification of this setup |

## How work proceeds

Spec-Driven Development by the rules of the parent project: `specs/README.md`,
`specs/constitution.md` and `.ai/AGENTS.md` in [olist-lakehouse](https://github.com/dataengy/olist-lakehouse). The owner approves a
specification before any code or infrastructure is written. Documents are written in English
with a Russian twin `<name>.ru.md`.

## Relation to the parent

| Repository | Owner | Link type | Connected as | Local sibling clone |
|---|---|---|---|---|
| [olist-lakehouse](https://github.com/dataengy/olist-lakehouse) | dataengy | parent of this submodule | `setups/sqlmesh-kestra-starrocks` in the parent | `../olist-lakehouse` |

When this setup gets code, it attaches the shared core [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core)
as its own submodule `core/`, so it never needs the parent. Why: ADR-0009 in the parent's `docs/adr/`.

**EN** | [RU](README.ru.md)
