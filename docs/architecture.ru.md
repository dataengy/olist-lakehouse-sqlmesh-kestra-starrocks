[EN](architecture.md) | **RU**

# Архитектура: sqlmesh-kestra-starrocks

*План.* Страница показывает цель сетапа настолько, насколько она описана в его README. То,
чего README не называет, показано как открытое и решается [спецификацией 001](../specs/001-sqlmesh-kestra-starrocks-deployment/spec.ru.md).
Контекст системы и остальные сетапы: `docs/architecture/c4/README.md` в родительском проекте
[olist-lakehouse](https://github.com/dataengy/olist-lakehouse). Подписи внутри схем оставлены английскими: это имена компонентов и команд.

## Путь данных

```mermaid
flowchart LR
    src[/"Olist dataset"/] --> ld["Load<br/>writer open"]
    ld --> ice[("Iceberg tables<br/>catalog and storage open")]
    ice --> sr[("StarRocks")]
    sm["SQLMesh or dbt: open<br/>models of the shared core"] -->|"runs SQL in"| sr
    ks["Kestra"] -.-> ld
    ks -.-> sm
```

## C4, уровень 2 — контейнеры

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

## Развёртывание

README не называет цель развёртывания. Ниже показаны логические узлы; тип хоста, загрузчик и хранилище определяет спецификация.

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

## Отличия от локального ядра

| Возможность | Локальное ядро | Этот сетап |
|---|---|---|
| Оркестрация | Airflow с Cosmos или Dagster, альтернативно | Kestra |
| Инструмент трансформаций | dbt | SQLMesh или dbt над теми же моделями: открыто (ADR-0010 родителя, proposed) |
| Витрины | ClickHouse | StarRocks |
| Таблицы | Iceberg, который пишет Spark | Iceberg; кто пишет, не решено |
| Брокер, семантический слой, BI | Redpanda или Kafka, MetricFlow и Cube, Metabase | не указано |

## Открытые пункты

- Как модели ядра запускаются на StarRocks. SQLMesh 0.237.0 не принимает dbt-проект с целью StarRocks (исходный код прочитан 2027-01-01); варианты — в ADR-0010 родителя, рекомендуется dbt с `dbt-starrocks`, без SQLMesh.
- Кто пишет таблицы Iceberg: сам StarRocks, Spark или другой загрузчик (вопрос 15 родителя).
- Каталог Iceberg и хранилище (вопрос 15 родителя).
- Какие таблицы создаёт сборка: собственные таблицы StarRocks или таблицы Iceberg.
- Цель развёртывания: одна машина с Compose или кластер (вопрос 15 родителя).
- Работает ли SQL общего ядра на StarRocks: он проверен только на DuckDB и ClickHouse.
- Брокер, семантический слой и BI: README не называет ни одного.

[EN](architecture.md) | **RU**
