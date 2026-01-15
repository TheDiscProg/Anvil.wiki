Anvil from version 0.2.1 uses Kamon for monitoring.
The following ***Kamon*** libraries are installed:

- *kamon-core* @ v2.8.0
- *kamon-jdbc* @ v2.8.0

The following counters are provided:
- Various `"anvil.{table name}.error.*"` for different errors
- Various `"anvil.{table name}.[select|insert|update|delete]"` for counting number of reads, inserts, updates and deletes

In addition, the following timers are available:
- Various `"anvil.{table name}.[select|insert|update|delete].timer"` for timing reads, inserts, updates and deletes.
