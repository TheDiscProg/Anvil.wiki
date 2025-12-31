### Why doesn't Anvil return the row data created after adding/inserting or when updating existing row/s?
There are a number of reasons for this:
1. In JDBC, the method `executeUPdate()` is specifically designed for SQL statements that modify data such as `INSERT`, `UPDATE`, `DELETE` and for DDL statements. As such, it returns an `Int` indicating the number of rows affected, which is useful for confirming the action.
2. One of the design aims of Anvil is performance. It is better to return the result, in this case the number of rows affected, rather than to carry out another query, whether this was required or not by the application, to get the row data.
3. Another reason is to give the software engineer full control of the actions carried out on the database based on what the application requirements are, rather than for us to determine the action carried out.

### Should I use the date and time classes in java.sql when mapping?
No...
The golden rule is choose one date and time model, i.e. either in java.sql package or java.time package.
In Anvil, we have decided to stick with java.time package. This makes sense with JDBC 4.2 and onwards.

### The Problem with UUID...
1. PostgreSQL has native support for UUID and, as such, Anvil can handle it using xxxObject.
2. MySQL does not have UUID data type. Anvil will use `BINARY`, rather than `VARCHAR`, but you can override this with your own reader/binder.
