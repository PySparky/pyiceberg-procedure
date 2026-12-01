# Third-party notices

The package does not vendor third-party source code, tests, or assets. Apache
Iceberg procedure names/syntax and Apache Spark SQL identifier/literal syntax
are public API references; the package generates SQL strings and does not
include Apache Iceberg or Apache Spark code. The `uv_build` backend is a
separate PEP 517 build requirement, not a runtime dependency or vendored
source; it retains its upstream license terms. Development tools are also
installed separately and retain their upstream licenses.

If third-party material is copied, adapted, or bundled later, record its exact source and license, preserve applicable notices, and include any required license text in the affected distribution.
