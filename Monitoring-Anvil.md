Anvil from version 0.2.1 uses Kamon for monitoring.
The following ***Kamon*** libraries are installed:

- *kamon-core* @ v2.8.0
- *kamon-jdbc* @ v2.8.0

The following counters are provided:
- Various `"anvil.{table name}.error.*"` for different errors
- Various `"anvil.{table name}.[select|insert|update|delete]"` for counting number of reads, inserts, updates and deletes

In addition, the following timers are available:
- Various `"anvil.{table name}.[select|insert|update|delete].timer"` for timing reads, inserts, updates and deletes.

The Kamon's JDBC instrumentation will automatically create Spans for prepared statements, used in Anvil, for PostgreSQL, MySQL, MariaDB, Oracle along with one or two other database JDBC drivers. See [Kamon's JDBC instrumentation page](https://kamon.io/docs/latest/instrumentation/jdbc/statement-tracing/).

Kamon's JDBC will also automatically gather performance metrics out of Hikari connection pool, as used in Anvil. See [for this link more information](https://kamon.io/docs/latest/instrumentation/jdbc/hikari/)
