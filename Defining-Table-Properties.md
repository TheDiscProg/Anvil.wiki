**Subject to Change**


Before a table can be mapped, the table properties need to be defined using the `TableProperties`:

* `table` - a String the name of the table exactly as it appears in the database
* `isNameSpecial` - a Boolean, indicates if the name of the table has special characters which would mean that we would need to enclose it using the databasase vendor's special character, i.e. back-tick or double quotes.
* `cachingKey` - a String; since a single table can have multiple mappings in Scala codebase and to avoid repeated calls for static data, such as `ResultSetMetaData`, the `TableMapping` creates it's own [Caffeine](https://github.com/ben-manes/caffeine) caching - see Note 2 below
* `dialect` - a one of `io.github.thediscprog.anvil.dialects.DbVendor` enum that Anvil uses to create SQL queries
* `columnNames` - either an empty list of string or a list of string of all the column names - see Note 1 below

As an example, consider a database table `users` where the class property names match the column names:

```
@PrimaryKey(SINGLE, List("id"), false)
case class User(
    id: Int,
    name: String,
    age: Option[Int],
    hobbies: List[String]
)

object User {
  val userProperties =
    TableProperties(table = "users", isNamingSpecial=true, cachingKey = "userTable", DbVendor.POSTGRESQL, Seq())
  // rest of code
}
```

In the case where the table's column names do not match the class property names:
```

@PrimaryKey(SINGLE, List("id"), false)
final case class Employee(
    userId: Int,
    userPosition: String,
    isEmployed: Boolean
)

object Employee {

  val employeeProperties = TableProperties(
    "employees",
    true,
    "employeeTable", 
    DbVendor.POSTGRESQL,
    Seq("id", "position", "active")
  )
  // Rest of code
}
```

## Notes
1. If manually defining `columnNames` in `TableProperties` the list **MUST** match exactly in the same order as in the case class as out of order can/will throw a runtime exception or have indeterminate results.
2. Please keep the following points in mind with the caching:
   * Try to keep the caching key names unique across the application as it is possible that, in future, the caching service will be removed from the mapping
    * Currently, the caching clears existing data after one hour, but in future development, that will be user-defined