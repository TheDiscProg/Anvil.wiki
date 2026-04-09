# Introduction
Once you have a `TableMapping` for your database table or relation, you can carry out additional DML actions. For the purposes of demonstrating, we will use `val customerFrm = repo.customerFRM` to add, update, or delete a row in the `CUSTOMER` table.

In the case of updating and deleting, the `Criteria` and `KeyValue` are explained in [how to read from a table wiki](https://github.com/TheDiscProg/Anvil/wiki/Reading-From-a-Table).

# Adding/Inserting a Row
The signatures for adding a row are:

`def <+(a: A): F[Int]`

`def add(a: A): F[Int]`

These are infix functions.

Imagine that want to insert a number of customers: `val newCustomerX = Customer(...)`, we can do the following:

```
   val inserted = for {
    affected1 <- customerFRM.add(newCustomer1)
    affected2 <- customerFRM <+ newCustomer2
    affected3 <- customerFRM add newCustomer3

   } yield (affected1 + affected2 + affected3)
```
Provided that the inserts were successfull, the `inserted` would be `F[3]`.


# Updating a Row
The signature for updating a row is:

```
def updateWhere(criteria: Criteria)(
      updateWith: List[KeyValue[Any]]
  ): F[Int]
```

The `criteria` is the matched clause, as in `WHERE` clause in SQL. It will return the number of matched rows that were updated.

``` 
   val updated = for {
   numberUpdated <- customerAddressFrm.updateWhere(custAddCriteria)(
        List(updateComment)
      )
   ...
   } yield numberUpdated
```

Provided that the updates was successful, `updated` would be `F[X]` where `X` is a number.


# Deleting a Row
Deleting is also similar to updating:

```
def deleteWhere(criteria: Criteria): F[Int]
```

It will return the number of rows that were deleted.
