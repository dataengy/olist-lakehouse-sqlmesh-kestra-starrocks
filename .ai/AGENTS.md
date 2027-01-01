**EN** | [RU](/.ai/AGENTS.ru.md)

# AGENTS.md — Olist Lakehouse: sqlmesh-kestra-starrocks

The contract for every coding agent in this repository: a planned setup with SQLMesh, Kestra and StarRocks over Iceberg.
It is a part of [Olist Lakehouse](https://github.com/dataengy/olist-lakehouse) and works when cloned alone. The full rules
are in the parent: [`AGENTS.md`](https://github.com/dataengy/olist-lakehouse/blob/main/.ai/AGENTS.md) and the [constitution](https://github.com/dataengy/olist-lakehouse/blob/main/specs/constitution.md).

## Read first

- [`README.md`](/README.md): what is here, its status and how to run it.
- [`specs/001-sqlmesh-kestra-starrocks-deployment/spec.md`](/specs/001-sqlmesh-kestra-starrocks-deployment/spec.md): what is to be built; its header says whether the owner approved it.
- [`docs/architecture.md`](/docs/architecture.md): the parts and how they connect.

## Only here

- SQLMesh cannot run the dbt package of the core on StarRocks: the owner chooses a way in [ADR-0010](https://github.com/dataengy/olist-lakehouse/blob/main/docs/adr/ADR-0010-kestra-and-sqlmesh.md) before anything is built.

## Rules

1. **Spec first.** No code, Compose file or infrastructure without a spec the owner approved. Unknowns are `[NEEDS CLARIFICATION: …]` in the spec, not guesses.
2. **Two languages.** `README.md`, `docs/**`, every `spec.md` and this file have a Russian twin, changed in the same commit. Check with the script of the parent: `python3 <parent>/scripts/docs_check.py <this clone>`.
3. **Core.** `core/` is the place of the submodule [olist-lakehouse-core](https://github.com/dataengy/olist-lakehouse-core). Change it in its own repository; here only the pin moves.
4. **Settings** come from `.env` only, without defaults in code. Secrets and data never enter git.
5. **Proof.** What was not run is marked *not verified*.
6. **Git.** Feature branches, Conventional Commits with the spec number (`feat(001): …`). Commit after every finished task and push straight away. The owner merges, tags and moves pins.

## Way of working

Spec-Driven Development decides what is built, [Superpowers](https://github.com/obra/superpowers) how it is built and
proven, [Ponytail](https://github.com/DietrichGebert/ponytail) how much. In Claude Code `.claude/settings.json` offers both
plugins and `olist`, the plugin of the parent: start with its skill `olist:sdd`.

**EN** | [RU](/.ai/AGENTS.ru.md)
