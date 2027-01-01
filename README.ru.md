[EN](README.md) | **RU**

# Olist Lakehouse: sqlmesh-kestra-starrocks

Самостоятельное развёртывание: SQLMesh, Kestra и StarRocks поверх Iceberg.

Это самостоятельный репозиторий сетапа: он должен запускаться, будучи склонированным отдельно,
со своей точкой входа `make run` и сгенерированным `scripts/run/index.html`. Он же подключён к
родительскому проекту [olist-lakehouse](https://github.com/dataengy/olist-lakehouse) как git-сабмодуль `setups/sqlmesh-kestra-starrocks`.

**Статус:** фундамент. В репозитории лежат черновик спецификации, страница архитектуры и
заготовка runbook развёртывания; развёртывать пока нечего. Всё, что помечено *план*, описывает цель.

## Стек

По первому абзацу выше; «открыто» там, где он молчит и решать должна спецификация.

| Возможность | Технология |
|---|---|
| Оркестрация | Kestra |
| Трансформации | SQLMesh; запустить dbt-пакет общего ядра на StarRocks он не может, вариант выбирает владелец (ADR-0010 родителя) |
| Таблицы | Iceberg; кто их пишет, каталог и хранилище не выбраны |
| Витрины | StarRocks |
| Брокер | открыто: README об этом молчит |
| Семантический слой и BI | открыто: README об этом молчит |
| Куда развёртывается | открыто: в README сказано только «самостоятельное» |

## Документы

| Файл | Что это |
|---|---|
| [docs/architecture.ru.md](docs/architecture.ru.md) | Путь данных, контейнеры C4 и схема развёртывания |
| [docs/runbooks/deploy.ru.md](docs/runbooks/deploy.ru.md) | Процедура развёртывания: заготовка, не проверено |
| [specs/001-sqlmesh-kestra-starrocks-deployment/spec.ru.md](specs/001-sqlmesh-kestra-starrocks-deployment/spec.ru.md) | Черновик спецификации этого сетапа |

## Как идёт работа

Spec-Driven Development по правилам родительского проекта: `specs/README.md`,
`specs/constitution.md` и `.ai/AGENTS.md` в [olist-lakehouse](https://github.com/dataengy/olist-lakehouse). Владелец утверждает
спецификацию до того, как пишется код или инфраструктура. Документы пишутся на английском
с русским двойником `<name>.ru.md`.

## Репозитории и связи

```mermaid
graph TD
  parent["olist-lakehouse"] -->|submodule setups/sqlmesh-kestra-starrocks| setup["olist-lakehouse-sqlmesh-kestra-starrocks"]
  setup -->|planned submodule core/| core["olist-lakehouse-core"]
```

| Репозиторий | Владелец | Тип связи | Как подключён | Пин |
|---|---|---|---|---|
| [olist-lakehouse](https://github.com/dataengy/olist-lakehouse) | dataengy | родитель | этот репозиторий — его сабмодуль `setups/sqlmesh-kestra-starrocks` | коммит gitlink в родителе |
| [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core) | dataengy | общее ядро, сабмодуль | планируется в `core/`, вместе с первым кодом | планируемый коммит gitlink |

Для запуска сетапу родитель не нужен. Почему: ADR-0001 и ADR-0009 в `docs/adr/` родителя.

[EN](README.md) | **RU**
