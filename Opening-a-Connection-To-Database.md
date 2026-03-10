# Overview
Anvil uses [HikariCP](https://github.com/brettwooldridge/HikariCP) for database connection management. It is a small, solid and high-performance JDBC connection pool library.

# Configuration
The first thing we need to do is create a [HikariConfig](https://github.com/brettwooldridge/HikariCP?tab=readme-ov-file#gear-configuration-knobs-baby) will all necessary and optional parameters. As an example:

```
  val config = new HikariConfig()
  config.setJdbcUrl("jdbc:postgresql://localhost:5432/")
  config.setUsername("user")
  config.setPassword("password")
```

# Get a Hikari DataSource
Use the `JdbcManager.getHikariDataSource(config: HikariConfig): HikariDataSource` 

# Final Thoughts
There is no need to manage the `JDBC DataSource` or `Connection`, `TableMapping` manages this using Cats-Effects' `Resource` to autoclose.
You may also notice that TableMapping's `getFRM` method uses `F[_]: {Monad, Logger, Sync}` - this ensures that the FRM logs at the specifid level and the calls to the database are synchronised, so, it's thread-safe.

## Flushing
Typically, you don't need to manually flush a connection before closing as the JDBC `close()` method, as t Anvil inherently ensures that all buffered changes are handled sanely.

