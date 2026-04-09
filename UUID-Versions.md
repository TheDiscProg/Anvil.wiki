# UUIDs

It's not unheard of UUIDs being used as primary keys. Different databases handle UUIDs differently. Hence, in Anvil, we had to write specific encoders/decoders to map UUIDs. This page describes the different versions of UUID and the confusion around it. You may want to read [Wikipedia's UUID page](https://en.wikipedia.org/wiki/Universally_unique_identifier) for more details, but we will restrict to that which interests us in database and JVM.

UUIDs are a 128-bit number, and the different versions specify how this is generated.

## UUIDv1
Version 1 uses the current timestamp and the MAC address of the device generating it. It should be used rarely, i.e. if for some reasons you need to know the exact time and the machine generating the ID. It is:

* Insecure
* Poor database sorting

Hence, not a good choice for using in databases primary keys, despite the fact that two properly generated UUIDs being the same is practically nil.

## UUIDv2
UUIDv2 is formally known as DCE Security version, and is designed to include some security information, such as UIDs and GIDs. It has a much higher collision risk, especially if the UUIDs are generated within 7 minutes. As with UUIDv1, it's not recommended to use it as a primary key in databases.

## UUIDv4
UUIDv4 is generated almost entirely from random numbers. It can be used for session IDs and tokens, but due to it's poor database indexing performance (can/will lead to fragmented database tables), it's not recommended for use as primary keys in database tables.

## UUIDv7
UUIDv7 consists of two parts:

* First 48 bits is the UNIX timestamp with millisecond precision
* Second 74 bits is a random number

Resulting in a UUID that can be used for sorting and almost nil collision risk. Hence, it can be used in database table's primary key.

In Anvil, we are going to be using exclusively UUIDv7 - [See Ticket](https://github.com/TheDiscProg/Anvil/issues/22).


