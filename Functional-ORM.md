The classic ORM implementation, that maps tables into classes and fields into properties has received a lot of critique and negative feedback. While the ORM libraries are handy for the basic usage, their performance start to deteriorate with larger data-sets.

We are proposing a different implementation of Data Management library, that is designed to be just as simple, yet preserve it's performance with the large data sets. To implement this, we had to "reinvent the wheel" by actually making it round.

## Core Concepts of Functional ORM

 - You should be able to access your SQL / NoSQL data through native data structure.
 - You must be in control as of when data is loaded and saved.
 - You must be able to control width (fields) and height (accessible dataset)
 - You need to be able to use multi-record SQL operations
 - You should be able to use inheritance
 - You should be able to use custom SQL in conjunction with generated SQL

The emphasis above is on your ability to control things, but instead of giving you "our way or the highway" we propose a perfect compromise.

## Mapping vs Data Sets

Object Mapping follows the principle of statically-typed languages and populate classes that follow your database schema. "user" table will map into "user" class.

Instead we introduce term "Dataset" that is a very similar to a "VIEW" in SQL, but is expressed in native language. Dataset properties/features:

 - base table with unique "id" field
 - strong/weak joins with other tables
 - physical fields or expressions based on base table or joined tables
 - conditions based on physical fields or expressions
 - list of active fields, that are necessary for result fetching

To give you example of a data-set let's look at the "user" table containing "is_admin" field as well as "password_changed_date" field, the "contact" table with "email" password.

1. Table "user" will be our master table in this data-set.
2. We will need to have strong join to "contact" on "contact.user_id = user.id"
3. Physical field "is_admin" from user table is a boolean, "password_changed_date" is date but the "email" field is string located in the "contact" table.
4. We will need extra expression "is_password_expired" defined as SQL expression around physical fields.
5. Condition for our data-set will use "is_password_expired" expression
6. Despite many fields, we only care about "email", which will be our active field.

## Functional ORM

In classic ORM, you change object property hoping it will end up in the database at some point. In Functional ORM, any change to the in-memory field will help you to build and execute "select" or "update" query.

Once your Dataset is defined, you can:

 - load record for specific ID
 - iterate through all records

If you decide that some values should be changed, you can manipulate the fields in-memory and then ask Functional ORM to send results back into SQL. Some conditions apply:

 - your changes must stay within defined Dataset
 - only altered values should be updated
 - strong/weak joins must be handled properly.
 - conditions must be honoured properly.

