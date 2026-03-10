# `TableMapping`

The `TableMapping` trait allows us to map a relational table on which we can carry out functional-type operations. In an application, there is no limit to how many mappings you can have to a database table. For example, imagine a database table called `customers` that contain all kinds of customer information, stored in multiple columns. Very often, we don't need to extract every piece of information. In some cases, we need certain some information, and in other cases, some other, i.e. different columns. Rather than getting or updating every piece of information, we can create a number of mappings that are specifically needed to carry out operations on them. This can improve performance considerably.

## How to Create FRM
Once you have a database data source, described [in another page](https://github.com/TheDiscProg/Anvil/wiki/Opening-a-Connection-To-Database), then, in the class where you map the table to a case class, you can, in the companion object, define a method to get your FRM instance.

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

  def userFRM[F[_]: Monad: Logger](dataSource: DataSource) =
    TableMapping.getTableReader[F, User](userProperties, dataSource)

}
```

Then, to get an instance, you would:

```
val userFrm = User.userFRM(dataSource)
```

Provided, of course, you have defined `F[_]` appropriately. As a note, although `java.sql.DataSource` is shown above, Anvil uses `HikariDataSource`.