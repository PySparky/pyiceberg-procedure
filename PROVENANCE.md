# License and source provenance

## Existing project source

- Before LIC-002, the available repository history contained three commits under the Cenz Wong GitHub identity. The README and `pyproject.toml` already declared MIT; LIC-002 commit [`b56fe47`](https://github.com/PySparky/pyiceberg-procedure/commit/b56fe478258d2ff195d4cc29a22e62ef35f29cea) added the matching license file and built-artifact metadata without changing package source or tests.
- Git author metadata is not itself proof of ownership or assignment. No per-file source map, contributor agreement, or copyright assignment was found in the repository.
- No third-party implementation code, tests, examples, or documentation passages were identified in the tracked package source during this review.
- Apache Iceberg's public Spark procedure documentation was consulted for procedure names and `CALL` syntax: [Spark procedures](https://iceberg.apache.org/docs/latest/spark-procedures/). Apache Spark 3.5.8's SQL identifier and literal references were consulted for delimiter and escape behavior: [identifiers](https://spark.apache.org/docs/3.5.8/sql-ref-identifier.html) and [literals](https://spark.apache.org/docs/3.5.8/sql-ref-literals.html). These are API references only; no code or documentation text was copied.

Record any future external code, tests, examples, documentation text, or assets here, including the upstream source, exact license, retained notice, and affected files. Keep third-party terms separate from this repository's MIT license.

ICE-003 changes only Python/package metadata, the build backend, tool tasks,
and compatibility documentation. The `uv_build` backend is an external build
dependency; it is not vendored or part of the runtime dependency set. Existing
source and test code is unchanged.

The repository-level `AGENTS.md` was written from PySparky issue #11 and the
owner's one-board decision. It is original project guidance and does not add
third-party text or change the existing MIT license scope.
