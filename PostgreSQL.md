## Inserts/Updates are not saved
There are 3 possibilities:
1. Check the database's autocommit is set to true - if it is set to false, either change it or using the JDBC connection, use the `commit()` method on it after each insert/update.
2. Make sure that all the updates happen on the same JDBC connection.
3. Check the URL of the connection that it includes the database - see notes below.

## JDBC Connection
### URL
Using `jdbc:postgresql://host:5432/` instead of `jdbc:postgresql://host:5432/mydb` will appear that everything is working but it's not!