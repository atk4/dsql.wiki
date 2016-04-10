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
$q -> where(
    'user.password_change_date',
    '<',
    date("Y-m-d", strtotime("-1 month"))
);
$q -> where('user.is_admin', true);
$q -> where('contact.email','is not', null);
foreach ($q as list($email)) {
    sendEmailNotification($email);
}
```

Agile Model:
```
// Business Logic
class Model_User {
  protected $table = 'user';
  function init(){
    parent::init();
    $this -> addField('is_admin')->type('boolean');
    $this -> addField('password_change_date')->type('date');

    $j_u = $this -> join('contact.user_id');
    $j_u -> addField('email');

    // Uses DSQL Expression
    $this -> addExpression('is_password_expired')->set(
        "IF ([] < [], 1, 0)",
        [
             $this->getElement('password_change_date'),
             date("Y-m-d", strtotime("-1 month"))
        ]
    )->type('boolean');
  }
}

// Query Logic
$m = new Model_User(['connection'=>$pdo]);
$m -> setActualFields(['email']);
$m -> addCondition('is_password_expired', true);
$m -> addCondition('is_admin', true);
$m -> addCondition('email', 'is not', null);
foreach ($m as $user) {
    sendEmailNotification($user['email']);
}
```

The difference between two libraries is that in DSQL you would typically take care of your
table aliases yourself and your query logic is rather monolithic and purpose-built. Agile Model
implementation splits up the 'Model Logic' from 'Query Logic'. Because your model
structure would not change throughout your application, it can be defined only once. The actual
queries rely on model definition. 

Both libraries above will execute **single query** and will stream results within foreach() loop.


## Update Operation

Classic ORM will allow you to modify object properties and will take care of saving those back
to the database. When you need to perform operation on multiple records, ORM falls short. Often
that means that a less efficient operation must be performed.

In Functional ORM you are in control of operations. After defining your Dataset it should be possible
for developer to use it inside another operation, such as multi-row update.

### Example

Continuing our past example, to collect emails of admin users who hasn't changed password in a while, let's add additional requirements. After sending notifications, we need set "last_reminder_date" field to the current date.

Classic ORM allows to simply change the field of multiple ORM objects and they would be stored back somehow. In Practice this generates either a series of UPDATE queries. If you wish to perform multi-row UPDATE, then you would have to write it yourself. Incidentally you have to keep in mind all the conditions or end up with a nasty and dangerous bug.

Functional ORM allows to express your existing "Dataset" as "condition" when you are building your UPDATE query. DSQL and Agile Models that implement Functional ORM requirements can perform this operation in a single query:

DSQL:
```
$q_sel = clone $q;
$q_sel -> del('field');
$q_sel -> field('user.id');

$q_upd = $q->query();
$q_upd -> table('user');
$q_upd -> where('id', $q_sel);
$q_upd -> set('last_reminder_date', new Expression('now())');
$q_upd -> update();
```

Agile Models:
```
// Query Logic
$m_sel = new Model_User(['connection'=>$pdo]);
$m_sel -> addCondition('is_password_expired', true);
$m_sel -> addCondition('is_admin', true);

$m_upd = new Model_User(['connection'=>$pdo]);
$m_upd -> addCondition('id', $m_sel -> fieldQuery('id'));
$m_upd -> dsql()
    -> set($upd->getElement('last_reminder_date'), new Expression('now())');
    -> update();
```

Both examples above will update records in the database using "IN" condition. 

N.B.: To the argument saying that you can perform "UPDATE" using multi-table conditions, this may not be supported in all database vendors, e.g. [SQLite](http://stackoverflow.com/a/2509921) and main purpose of example is to demonstrate use of query building.

## Active Record

Above I was highlighting the differences between Classing ORM and Functional ORM. The common feature of both is ability to manipulate individual records (e.g. Active Record)

Classic ORM:
```
foreach ($query as $user) {
   $user->last_reminder_date = time();
}
```

Agile Models:
```
foreach ($m as $user) {
    $user['last_reminder_date'] = time();
    $user->save();
}
```

DSQL is not an ORM, but you can create update queries:

```
$query->filed('id');
$query->set('last_reminder_date', date('Y-m-d'));

foreach ($query as $row) {
    $query -> delete('where');
    $query -> where('id', $row['id']);
    $query -> update();
}
```

The three examples illustrate differences vividly. Classic ORM would create a new object $user for each record iteration, then execute database "upadate" either right away, or later, grouping multiple queries together. This creates memory management overheads and as well - you are not in control of the save operation.

Agile Models will generate one update query per save() call. DSQL is not really ORM, but it can help you to build update queries. Both libraries reuse existing object keeping memory overheads to the minimum. ($user/$m refer to same object).

You may say that Agile Models are not using queries efficiently, but it's due to developers decision to perform save at every iteration. Agile Models library is not designed to optimize / cache your queries, but rather to supply you with tools to build a more efficient queries:

```
$ids = [];
foreach ($m as $user) {
    $ids = $user->id;
}
$m->dsql()->where('id', $ids)->set('last_reminder_date', date('Y-m-d'))->update();
```

# Conclusion

To conclude, Functional ORM must still operate like a Classic ORM implementation following Active Record pattern, but it must give full control over data retrieval and storing to developer, so that he can introduce necessary performance optimisation and scalability through a custom-built queries.
