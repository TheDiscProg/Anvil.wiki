One of the aims of Anvil is for it to be easily extensible for databases and data types that are not already supported by default. This gives developers and organisations flexibility to use databases/storage of choice, provided a JDBC library exists for it.

## How do I add support for an unsupported database?
Implement `io.github.thediscprog.anvil.dialects.SqlDialect` and use this in your `TableProperties` configuration. 

## How do I override default JDBC reader/converter or I am getting runtime exception "No reader for JDBC type XXXX found" error

Let's assume that we want to override the default Anvil behaviour for the JDBC `Type.OTHER` and have our own specific class map this to, which we will call `MyObject` for demonstration purposes:

1. Implement a `JDBCConverter[T]`, i.e. implement:
```
given myObjectConverter: JDBCConverter[MyObject] with {

    override val getClassType: String = "MyObject Coverter"

    def convertToScala(value: Any): MyObject = ...
}
```
Note that this should be an implicit/given object.

2. Implement a `JDBCReader[T]`, i.e. implement in an object:
```
val myObjectReader = new JDBCReader[MyObject]() {
    override def readFromDb(index: Int, rs: ResultSet): MyObject = ...

}
```

3. Create a class that extends JDBCReaderSelector so that it selects your reader before selecting default readers:
```
class MyObjectReaderSelector extends JDBCReaderSelector {
  override def getJdbcReader(value: Int, fieldType: String): JDBCReader[?] =
    value match
      case Types.OTHER =>
        fieldType match
          case "UUID"     => uuidReader
          case "MyObject" => myObjectReader
    super.getJdbcReader(value, fieldType)
}
```

4. Use the above class in the FRM:
```
def customerFRM[F[_]: {Monad, Logger}](connection: Connection) =
    TableMapping.getFRM[F, Customer](customerProperties, connection, new MyObjectReaderSelector())
```

## Important Notes to Remember
1. Datatype UUID is mapped to JDBC `Types.OTHER` and Anvil uses the property type to match `OTHER` to specific classes, such as `UUID`, as in the above case. In cases where there may be multiple mappings from JDBC to Scala, we use the `fieldType` extracted from the mapping case class, such as `Int`, `String` etc. In step (3) above, you can just simply match to `MyObject` and then let it fall through to the rest of matching in the parent class.
