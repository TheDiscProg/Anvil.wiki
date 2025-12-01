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

# Open JDBC Connection
There are two ways to connect to the database depending on what you want: a JDBC Connection object or a enclosed JDBC Connection object, such as Cats-Effect Async extending object:
```
import io.github.thediscprog.anvil.*

val dbConn: Connection = JdbcConnection.openJdbcConnection(config)
// For IO
val dbConnIO: IO[Connection] = JdbcConnection.openJdbcConnectionF[IO](config)
```

# Final Thoughts
## Closing Connection
Closing the connection, including the enclosed connection:
```
 JdbcConnection.closeJdbcConnection(dbConn)
 
 // For F[_]
 JdbcConnection.closeJdbcConnectionF(dbConn)
 // Which returns a F[Unit]
```
## Flushing
Typically, you don't need to manually flush a connection before closing as the JDBC `close()` method, as that what Anvil uses underneath, inherently ensures that all buffered changes are handled sanely.

