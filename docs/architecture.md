**EN** | [RU](architecture.ru.md)

# Architecture: sqlmesh-kestra-starrocks

*Planned.* This page shows the target of the setup as far as its README states it. What the
README does not name is shown as open and is decided by [spec 001](../specs/001-sqlmesh-kestra-starrocks-deployment/spec.md).
The system context and the other setups: `docs/architecture/c4/README.md` in the parent project
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse).

## Data path

```mermaid
flowchart LR
    src[/"Olist dataset"/] --> ld["Load<br/>writer open"]
    ld --> ice[("Iceberg tables<br/>catalog and storage open")]
    ice --> sr[("StarRocks")]
    sm["SQLMesh or dbt: open<br/>models of the shared core"] -->|"runs SQL in"| sr
    ks["Kestra"] -.-> ld
    ks -.-> sm
```

## C4 level 2 — containers

```mermaid
C4Container
    title sqlmesh-kestra-starrocks — containers (planned)
    Person(eng, "Engineer")
    System_Ext(src, "Olist dataset")
    System_Boundary(s, "sqlmesh-kestra-starrocks setup") {
        Container(ks, "Orchestrator", "Kestra", "Schedules and observes loads and builds")
        Container(ld, "Loader", "technology open", "Writes the raw tables")
        ContainerDb(ice, "Lakehouse tables", "Iceberg", "Catalog and storage open")
        Container(sm, "Transformations", "SQLMesh or dbt: open", "Runs the models of the shared core")
        ContainerDb(sta, "State store", "Postgres, only with SQLMesh", "State of SQLMesh")
        ContainerDb(sr, "Serving store", "StarRocks", "Reads Iceberg, serves the marts")
    }
    Rel(eng, ks, "Operates")
    Rel(ks, ld, "Triggers loads")
    Rel(ks, sm, "Triggers builds")
    Rel(ld, src, "Reads source files")
    Rel(ld, ice, "Writes raw tables")
    Rel(sm, sr, "Runs models")
    Rel(sm, sta, "Keeps its state", "only with SQLMesh")
    Rel(sr, ice, "Reads through an external catalog")
```

## Deployment

The README does not name the target. The view below shows the logical nodes; the host type, the loader and the storage are decided by the spec.

```mermaid
C4Deployment
    title sqlmesh-kestra-starrocks — deployment (planned, target open)
    Deployment_Node(host, "Deployment host", "type open: one machine with a Compose runtime, or a cluster") {
        Deployment_Node(orc, "Orchestration", "Kestra") {
            Container(ks, "Kestra server", "Kestra", "UI, scheduler, workers")
            Container(sm, "SQLMesh or dbt", "Python", "Started by Kestra as a task")
        }
        Deployment_Node(data, "Data services", "containers") {
            ContainerDb(sr, "StarRocks", "StarRocks", "Serving store")
            ContainerDb(sta, "State store", "Postgres", "Only with SQLMesh")
        }
        Deployment_Node(st, "Storage", "type open") {
            ContainerDb(ice, "Iceberg tables", "Iceberg", "Catalog and files")
        }
    }
    Rel(ks, sm, "Runs")
    Rel(sm, sr, "Runs models")
    Rel(sr, ice, "Reads")
```

## Differences from the local core

| Capability | Local core | This setup |
|---|---|---|
| Orchestration | Airflow with Cosmos or Dagster, as alternatives | Kestra |
| Transformation tool | dbt | SQLMesh or dbt over the same models: open (ADR-0010 in the parent, proposed) |
| Serving | ClickHouse | StarRocks |
| Tables | Iceberg written by Spark | Iceberg; the writer is open |
| Broker, semantic layer, BI | Redpanda or Kafka, MetricFlow and Cube, Metabase | not stated |

## Open points

- How the models of the core run on StarRocks. SQLMesh 0.237.0 rejects a dbt project whose target is StarRocks (source read on 2027-01-01); the options are in parent ADR-0010, recommended is dbt with `dbt-starrocks`, without SQLMesh.
- Who writes the Iceberg tables: StarRocks itself, Spark or another loader (parent question 15).
- The Iceberg catalog and storage (parent question 15).
- Which tables the build creates: native StarRocks tables or Iceberg tables.
- The deployment target: one machine with Compose, or a cluster (parent question 15).
- Whether the SQL of the shared core runs on StarRocks: it was checked on DuckDB and ClickHouse only.
- Broker, semantic layer and BI: the README names none.

**EN** | [RU](architecture.ru.md)
