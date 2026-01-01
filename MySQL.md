## Storing UUID in MySQL
MySQL does not have a UUID data type. Hence, the recommended way to store it is in a `BINARY(16)` column. However, there are two ways to store UUID in such a column:

** 1. Using `UNHEX`: **
```
INSERT INTO t (uuid_col)
VALUES (UNHEX(REPLACE('550e8400-e29b-41d4-a716-446655440000', '-', '')));
```
This stores the UUID in standard byte order.

** 2. Using `UUID_TO_BIN`: **
```
UUID_TO_BIN(uuid, 1)
```
In this case,MySQL reorders the bytes for index locality, which requires reversing the MySQL ordering.

Anvil assumes, and uses, that the byte order is in standard byte order (option 1 above). If you are using option 2, extend `MySqlDialect` and override `getDBTypeReader` method using:

```
override def getDBTypeReader(
      jdbcType: Int,
      scalaFieldName: String,
      columnTypeName: String
  ): JDBCReader[?] | Boolean = {
    jdbcType match
      case Types.BINARY =>
        if (scalaFieldName == "UUID") {
          yourUUIDReader
        } else {
          false
        }
      case _ => false
  }
```
You will also need to create a `given` (implicit) `JDBCConverter[UUID]` instance and `JDBCReader[UUID]` with the `using` the converter.


