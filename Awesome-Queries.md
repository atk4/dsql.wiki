This page is featuring various "awesome" queries that can be produced with DSQL. This page should show differences in DSQL flexibility compared to other query builders. Add some queries below:

1. Assume existence of Connection $c. 
2. Show DSQL code as well as produced SQL code. Indent everything nicely.
3. Add description on what query does.
4. Add title with good explanation, why this query is awesome.

## Composing sub-queries for where-in condition

Problem: Perform query where field matches sub-select. Not many query builders support this, but some that do, typically use closure: http://stackoverflow.com/a/16815955/204819.

DSQL uses separate object instead:

```
function getExpiredUsers($c)
{
    return $c->table('user_order')->field('user_id');
}

$users_with_orders = $c->table('user')
    ->where('id', getExpiredUsers($c))
    ->field('count(*)');
```

The above code produces query:
```
select count(*) from user where id in (select user_id from user_order)
```

The awesomeness of DSQL is ability to "modify" your sub-query after it's created:
```
$users_with_big_orders = $c->table('user')
    ->where('id', getExpiredUsers($c)->where('amount','>',100))
    ->field('count(*)');
```

Producing:
```
select count(*) from user where id in 
   (select user_id from user_order and amount > 100)
```

Using object for a sub-query gives more flexibility to developer.

## Selecting from Sub-Query

Sometimes you need to select result from another query, e.g:
```
SELECT COUNT(*) FROM 
 (SELECT * FROM abc GROUP BY col1) AS a;
```
While other query builders struggle to offer an elegant solution (http://stackoverflow.com/a/24838367/204819), DSQL does offer awesomely simple way to do the task:

```
$q = $c->dsql()->table(
    $q->dsql()->table('abc')->group('col1'),
    'c'
)->field('count(*)');
```

