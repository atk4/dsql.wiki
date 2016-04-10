The classic ORM implementation, that maps tables into classes and fields into properties has received a lot of critique and negative feedback. While the ORM libraries are handy for the basic usage, their performance start to deteriorate with larger data-sets.

We are proposing a different implementation of Data Management library, that is designed to be just as simple, yet preserve it's performance with the large data sets. To implement this, we had to "reinvent the wheel" by actually making it round.

## Core Concepts of Functional ORM

 - You should be able to access your SQL / NoSQL data through data structure of your programming language.
 - You must be in control as of when/how data is loaded and saved.
 - You must be able to control width (fields) and height (accessible dataset)
 - You need to be able to use multi-record SQL operations
 - You should be able to use inheritance
 - You should be able to use custom SQL in conjunction with generated SQL

Classic ORM often offers you "our way or the highway". With Functional ORM you can experience the benefits without crippling your experience.

## Data Sets

Object Mapping follows the principle of statically-typed languages and populate classes that follow your database schema. "user" table will map into "user" class.

Functional ORM uses concept "Dataset" that is a very similar to a "VIEW" in SQL, but is expressed in your programming language. Dataset properties/features:

 - master table with unique "id" field
 - strong/weak joins with other tables
 - physical fields or expressions based on master table or joined tables
 - conditions based on physical fields or expressions
 - list of active fields, that are necessary for result fetching

### Example

In this example, our task will be to retrieve emails for all the admins with expired password, so that we can email them a reminder.

Our Dataset for this task will use a master table "user" containing "id", "is_admin" and "password_changed_date" fields. This will be joined with "contact" table where we will find "email" field.

1. Table "user" will be our master table.
2. We will need to have strong join to "contact" on "contact.user_id = user.id"
3. Physical field "is_admin" from user table is a boolean, "password_changed_date" is date but the "email" field is string located in the "contact" table.
4. We will need extra expression "is_password_expired" defined as SQL expression around physical fields.
5. Condition for our data-set will use "is_password_expired" expression
6. Despite many fields, we only care about "email", which will be our active field.

Above actions define our "Dataset" which in itself is a stream of key / value pairs, but is specifically crafted for our task.

## Select operation

Classing ORM will load records for you automatically as you traverse. You are not in control of the load operations. Practically this often leads to situations where more data is retrieved than it is necessary:

 - all fields are retrieved even if you need a few
 - all related records are loaded even if you need first 10

Functional ORM helps you to define Dataset first, apply all the condition and make decision on which
fields will be needed. The "select" operation can be either sent to the database server or used inside
other query as expression.

### Example

In this example we try to retrieve emails for all the admins with expired password. Our Dataset has already been defined above and should we execute it with the database, we will get data stream with the following:

    1: {email => "jason.day@gmail.com"},
    2: {email => "paxton@gmail.com"},
    3: {email => "jason.dyck@gmail.com"},

In contrast classic ORM operates with "tables" and would have to:
 - load data from "user" table that match "admin"=true criteria
 - perform 20 load operations to fetch email.

This is called N+1 problem. It is often optimized by pre-fetching "ID"s and then loading all 20 "contact" records simultaneously. This implementation faces another problem of pre-loading too much data. With large database this means huge overheads one way or another.

Functional ORM relies on SQL "join" feature to deliver the data just like you need it. DSQL and Agile Models follow principles of Functional ORM making the above query possible:

DSQL:
```
$q = new Query(['connection'=>$pdo]);
$q -> table('user');
$q -> join('contact.user_id');
$q -> field('contact.email');
$q -> where('user.password_change_date', '<', date("Y-m-d", strtotime("-1 month"))]);
$q -> where('user.is_admin', true);
foreach ($q as list($email)) {
    sendEmailNotification($email);
}
```

Agile Model:
```
// Business Logic (would typically have a dedicated class)
$m = new Model(['connection'=>$pdo, 'table'=>'user']);
$m -> addField('is_admin')->type('boolean');
$m -> addField('password_change_date')->type('date');
$m -> hasOne('User');

$j_u = $m -> join('contact.user_id');
$j_u -> addField('email');

$m -> addExpression('is_password_expired')->set(
    "IF ([] < [], 1, 0)", 
    [$m->getElement('password_change_date'), date("Y-m-d", strtotime("-1 month"))]
)->type('boolean');

// Query Logic
$m -> setActualFields(['email']);
$m -> addCondition('is_password_expired', true);
$m -> addCondition('is_admin', true);
foreach ($m as $user) {
    sendEmailNotification($user['email']);
}
```

## Update Operation






Some libraries exist, that will group 20 loads together and reduce









In classic ORM, you change object property hoping it will end up in the database at some point. In Functional ORM any change to the in-memory field will help you to build and execute "select" or "update" query.

Once your Dataset is defined, you can:

 - load record for specific ID
 - iterate through all records

If you decide that some values should be changed, you can manipulate the fields in-memory and then ask Functional ORM to send results back into SQL. 

## Updating your database