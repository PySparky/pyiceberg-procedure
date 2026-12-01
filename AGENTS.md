# pyiceberg-maintenance — Agent Instructions

Python library that generates Apache Iceberg `CALL` SQL statements from Python data structures. Zero dependencies; pure string-building logic.

## Shared project tracking

Use the single private organization-level GitHub Project for strategic work
across all PySparky repositories. Keep issues in their owning repositories and
add active strategic work when you have maintainer access. Contributors without
Project access should use issues in the owning repository; board access is not
required to contribute. Do not create another organization, repository, team,
or local Kanban board. Follow the [organization project-tracking policy](https://github.com/PySparky/.github/blob/main/CONTRIBUTING.md#project-tracking-and-recovery).
For substantial work, use a private workspace `TASK.md` checklist; do not
create remote issues for temporary steps.

## Project layout

```
src/pyiceberg_maintenance/   # library source (uv_build src-layout)
tests/                       # pytest test suite
pyproject.toml               # build, deps, pytest config
CHANGELOG.md
```

## Build & test commands

```bash
# Run tests (preferred — uses the locked uv environment)
uv run --locked pytest

# Run tests with coverage
uv run --locked pytest --cov=src

# Build wheel + sdist
uv build
```

## Core API (src/pyiceberg_maintenance/)

| Symbol | Purpose |
|---|---|
| `generate_iceberg_call(catalog, procedure, arguments)` | Builds a `CALL <catalog>.system.<procedure>(...)` string |
| `RawSQL(value)` | Wraps a string to be emitted verbatim (no quoting) — used for `TIMESTAMP`, `DATE`, etc. |
| `_format_sql_value(val)` | Internal recursive type dispatcher; raises `ValueError` for unsupported types |

Type mapping is documented in [README.md](README.md#type-mapping).

## Conventions

- **`bool` before `int`**: `bool` is a subclass of `int` in Python. `isinstance` checks in `_format_sql_value` must test `bool` first or it will be emitted as `1`/`0` instead of `true`/`false`.
- **`RawSQL` is the escape hatch**: never build raw SQL strings by hand — wrap them in `RawSQL`.
- **No external dependencies**: keep `dependencies = []` in `pyproject.toml`. Dev deps go in `[dependency-groups] dev`.
- **Python baseline**: the package requires Python 3.10 or newer. CI currently tests Python 3.10.22 and 3.11.18; do not claim additional tested minors without evidence.
- **Tests use `_normalize_sql`** to strip insignificant whitespace before asserting output equality. Use this helper in new tests rather than hard-coding exact indentation.

## Common pitfalls

- Adding a new Python type to `_format_sql_value`? Put it **before** the `str` catch-all and **after** the `bool` guard.
- Dict keys in `map(...)` output are also recursively formatted via `_format_sql_value`, so they follow the same quoting rules as values.
