# pyiceberg-maintenance

Python utilities for generating Apache Iceberg maintenance `CALL` statements
from plain Python data structures — no string templating required.

## Installation

```bash
pip install pyiceberg-maintenance
pip install git+https://github.com/PySparky/pyiceberg-procedure.git
```

## Compatibility

The package requires Python 3.10 or newer. CI currently verifies Python
3.10.22 and 3.11.18. It only generates SQL text and has no runtime
dependencies; PySpark, Java, and Iceberg runtime artifacts are not required to
install or use the string builder. Generated statements target Spark SQL. The
literal escaping behavior was checked with Spark 3.5.8, as described below.

## Quick start

```python
from pyiceberg_maintenance import RawSQL, generate_iceberg_call

# 1. rewrite_data_files with options map
print(generate_iceberg_call(
    catalog="spark_catalog",
    procedure="rewrite_data_files",
    arguments={
        "table": "db.sample",
        "options": {
            "min-input-files": 2,
            "remove-dangling-deletes": True,
        },
    },
))
# CALL spark_catalog.system.rewrite_data_files(
#     table => 'db.sample',
#     options => map('min-input-files', 2, 'remove-dangling-deletes', true)
# );

# 2. expire_snapshots with a raw TIMESTAMP expression and an id array
print(generate_iceberg_call(
    catalog="hive_prod",
    procedure="expire_snapshots",
    arguments={
        "table": "db.sample",
        "older_than": RawSQL("TIMESTAMP '2021-06-30 00:00:00.000'"),
        "snapshot_ids": [123, 456],
    },
))
# CALL hive_prod.system.expire_snapshots(
#     table => 'db.sample',
#     older_than => TIMESTAMP '2021-06-30 00:00:00.000',
#     snapshot_ids => array(123, 456)
# );
```

## API

### `generate_iceberg_call(catalog, procedure, arguments) -> str`

| Parameter   | Type              | Description                                      |
|-------------|-------------------|--------------------------------------------------|
| `catalog`   | `str`             | Spark catalog name, e.g. `"spark_catalog"`       |
| `procedure` | `str`             | Iceberg system procedure, e.g. `"rewrite_data_files"` |
| `arguments` | `dict[str, Any]`  | Named arguments; values are auto-converted       |

### `RawSQL(value: str)`

Wrap a SQL expression in `RawSQL(...)` to have it emitted verbatim — useful for
`TIMESTAMP`, `DATE`, and other expressions that must not be quoted by the
library. `RawSQL` performs no validation or escaping; only pass trusted SQL,
never user-controlled or otherwise untrusted input.

### Type mapping

| Python type | SQL output                                |
|-------------|-------------------------------------------|
| `RawSQL`    | verbatim string                           |
| `bool`      | `true` / `false`                          |
| `int`, finite `float` | numeric literal                 |
| `str`       | single-quoted literal with Spark escapes  |
| `list`      | `array(item, ...)`                        |
| `dict`      | `map(k, v, ...)`                          |
| `None`      | `NULL`                                    |

Non-finite floats (`NaN`, positive infinity, and negative infinity) and values
outside this table raise `ValueError` instead of emitting SQL tokens whose
meaning can vary by parser.
`None` is valid as a SQL `NULL` value, but not as a Python mapping key because
Spark SQL map keys cannot be null.

## SQL boundaries and safety

Catalog, procedure, and named argument values are SQL identifiers. Ordinary
Spark identifiers are emitted unchanged; other names are enclosed in
backticks, with embedded backticks doubled. String values use Spark SQL's
default backslash escaping for apostrophes and backslashes. This behavior was
checked with Spark 3.5.8; the legacy
`spark.sql.parser.escapedStringLiterals` setting changes how Spark interprets
string escapes, so validate generated literals if that setting is enabled.

This package generates statement text and does not execute it, bind
parameters, check catalog privileges, or decide whether a maintenance
procedure is appropriate. Review generated operations before executing them.

The syntax references are Apache Iceberg's
[Spark procedures](https://iceberg.apache.org/docs/latest/spark-procedures/)
and Apache Spark 3.5.8's [SQL identifiers](https://spark.apache.org/docs/3.5.8/sql-ref-identifier.html)
and [SQL literals](https://spark.apache.org/docs/3.5.8/sql-ref-literals.html).

## Development

Use mise for pinned developer tools and uv for the project environment:

```bash
mise install python@3.11.18 uv@0.13.10
uv sync --locked
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy src
uv build
python scripts/check_license_consistency.py --dist dist
```

## License

Original code and documentation are licensed under the [MIT License](LICENSE). See
[PROVENANCE.md](PROVENANCE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
