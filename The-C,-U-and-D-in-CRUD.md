# Introduction
Once you have a `TableMapping` for your database table or relation, you can carry out additional DML actions. For the purposes of demonstrating, we will use `val customerFrm = repo.customerFRM` to add, update, or delete a row in the `CUSTOMER` table.

# Adding/Inserting a Row
The signature for adding a row is:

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


# Deleting a Row
