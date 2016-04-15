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

## Avoiding AND / OR hell

In some queries you need to have AND/OR nested conditions and the way how "orWhere" method is implemented in some query builders make it difficult to produce a logical results. If you change the order of your "where" statement, you get a different result.

DSQL is awesome because you can call "where" in any sequence and you always get the same result. So how would it deal with a query like described here: http://stackoverflow.com/q/22210447/204819?

```
select
  count(*) as aggregate
from
  books 
inner join
  apartments on apartment_id = apartments.id 
where (
     (date_ini <= ? and date_fin > ?) 
  or (date_ini < ? and date_fin >= ?) 
  or (date_ini >= ? and date_fin <= ?)
  ) and col1=?
```

This actually is quite simple in DSQL:

```
$q = $c->dsql()->table('books')->field('count(*)', 'aggregate');
$q -> join('appartments.appartment_id');
$q -> where(
  $q->orExpr()
    ->where( $q->andExpr()->where('date_ini<=',$di[1])->where('date_fin>',$df[1]) )
    ->where( $q->andExpr()->where('date_ini<=',$di[2])->where('date_fin>',$df[2]) )
    ->where( $q->andExpr()->where('date_ini<=',$di[3])->where('date_fin>',$df[3]) )
);
$q -> where('col1', $col);
```

The definition is much more simple and linear with DSQL and you can even easily implement a loop to define
your date range conditions:

```
$q = $c->dsql()->table('books')->field('count(*)', 'aggregate');
$q -> join('appartments.appartment_id');

$date_range = $q->orExpr();
for ($i=1; $i<=3; $i++) {
  $date_range->where(
    $q->andExpr()->where('date_ini<=',$di[$i])->where('date_fin>',$df[$i])
  );
}

$q -> where($date_range);
$q -> where('col1', $col);
```

