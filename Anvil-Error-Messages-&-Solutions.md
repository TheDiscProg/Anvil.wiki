## java.lanClassCastException with message: class None (or Some(XXX) cannot be cast to class XXX
This happens when the column in the database hasn't been defined as `NOT NULL`, but the corresponding property in the case class is not defined as an Option[XXX].

## java.lang.IndexOutOfBoundsException, with message: X (where X is some number)
Check the `TableProperties`'s `columnNames` for a repetition of a column name. Basically, more columns have been defined than there are in the table or properties in the case class.