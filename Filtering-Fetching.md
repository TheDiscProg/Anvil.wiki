# Overview
Once you have a `TableMapping` for a table, then you can use it for filtering or fetching.

# Methods available for filtering
The following methods are available for fetching row data that are decoded to the case class A:

* `def /~> (criteria: Criteria): F[List[A]]` - same as `filter` method
* `def /->(criteria: Criteria): F[List[A]]` - same as `filterDistinct` method
* `def /? (criteria: Criteria):F[Option[A]]` - same as `headOption` method
* `def filterDistinct(criteria: Criteria): F[List[A]]` - method to get distinct results from the table that meet the criteria using the `SELECT DISTINCT` SQL
* `def filter(criteria: Criteria, distinct: Boolean = false): F[List[A]]` - a general method to fetch results from the table that meet the criteria; if the `distinct` flag is set to `true`, then it becomes a `filterDistince`
* `def headOption(criteria: Criteria): F[Option[A]]` - gets the head option if one is available or None

All methods are infix defined.

# `KeyValue[T]`
In both filtering results and updating rows, the class `KeyValue` is used to set the conditions for the SQL's `WHERE` clause.

The definition for `KeyValue` is:
```
 case class KeyValue[T](key: String, value: T, operand: Operand = Operand.EQ)
```
* `key`: this is the name of the column in the table
* `value`: the type `T`, such as `Int`, `String` etc., that will be used
* `operand`: the comparison operator to use; the default is `EQ`

## `Operand`
The following comparison operators are defined in the enumeration `Operand`:
1. `EQ` - equals resulting in `=`
2. `LESS_THAN` - resulting in `<`
3. `GREATER_THAN` - resulting in `>`
4. `LIKE` - resulting in `LIKE` SQL operator

# Criteria
In order to fetch results from the table, a list of `Criteria` is used. If the `criteria` list is empty, then no matching, i.e. no `WHERE` SQL clause is used. If there are more than one `Criteria`, then each of the conditions are _**ANDed**_.

The `criteria` list itself is made of a list of `Where` trait. There are 3 case class implementations of `Where`:
1. `AND` - contains a list of `KeyValue` for where the `AND` keyword in the SQL for each `KeyValue`
2. `OR` - contains a list of `KeyValue` for where the `OR` keyword in the SQL for each `KeyValue`
3. `IN` - contains the `columnName` and a list of values for where the `IN` keyword is used in the SQL

# Examples
```AND(List(KeyValue("id", 1, Operand.GREATER_THAN)))``` will result in `WHERE (id>1)`

```AND(List(KeyValue("id", 1, Operand.LIKE)))``` will result in `WHERE (id LIKE 1)`

```AND(List(KeyValue("id", 1), KeyValue("name", "John")))``` will result in `WHERE (id=1 AND name="John")`

```OR(List(KeyValue("id", 1), KeyValue("name", "John")))``` will result in `WHERE (id=1 OR name='John')`

```IN[Int]("id", List(1, 2))``` will result in `WHERE WHERE (id IN (1,2))`

And, finally, a more complicated one:
```
val inClause  = IN[Int]("id", List(1, 2))
val orClause  = OR(List(KeyValue("id", 1), KeyValue("name", "John")))
val andClause = AND(List(KeyValue("id", 1), KeyValue("name", "John")))
val clauses   = Criteria.getWhereClause(List(inClause, orClause, andClause))
```
will result in `WHERE (id IN (1,2)) AND (id=1 OR name='John') AND (id=1 AND name='John')`
