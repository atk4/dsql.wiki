Query Builders from other frameworks have left way too many users forced to use "raw" queries. We take our
"Any Query" commitment very seriously, so we [looked for developers in trouble](http://stackoverflow.com/search?q=%5Bquery-builder%5D+complex) and decided to make sure DSQL can be used in all of those cases.

(Feel free to add more examples to this page, preferable based on a practical need)


## Selecting from Sub-Query

Sometimes you need to select result from another query, e.g:
```
SELECT COUNT(*) FROM 
 (SELECT * FROM abc GROUP BY col1) AS a;
```

A fellow developer was having a problem and was forced to use some complex internal hack (http://stackoverflow.com/a/24838367/204819). DSQL offers awesomely simple way to do the task:

```
$q = $c->dsql()->table(
    $q->dsql()->table('abc')->group('col1'),
    'c'
)->field('count(*)');
```

## Avoiding AND / OR hell

In some queries you need to have AND/OR nested conditions and the way how "orWhere" method is implemented in most query builders make it difficult to produce a logical results - changing order of method calls also change the result you'll be getting from the query.

DSQL is awesome because you can methods in any sequence and you always get the same result. So how would it deal with a query like described here: http://stackoverflow.com/q/22210447/204819?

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

Here is DSQL code:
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

## Complex Join
DSQL is awesome because it can express any query. Other query builders can struggle with complex queries as described in http://stackoverflow.com/questions/28211584/complex-join-in-laravel-query-builder:

```
select
  r.counted,day (date) as day, month   (date) as month, year   (date)
from
  dates 
left join (
  select
    created_at,COUNT(created_at) counted ,day (created_at) as day,
    month  (created_at) as month, year (created_at) as year
  from
    analytics 
  where
    type = 1 and project_id = 1
  group by
    `year`, `month`, `day`
  order by
    `year` desc
  ) r on `dates`.`date` = DATE_FORMAT(r.created_at, '%Y-%m-%d') 
where
  `date` between '2015-01-01' and '2015-02-01' 
```

It's quite simple to build this with DSQL:

```
$an = $c->dsql()->table('analytics')->where('type',1)->where('project_id',1);
$an -> field([
  'created_at', 'counted'=>'count(created_at)', 'day'=>'day(created_at)',
  'month'=>'mounth(created_at)', 'year'=>'year(created_at)'
]);
$an -> group('year,month,day');
$an -> order('year desc');

$q = $c->dsql()->table('dates');
$q -> join($an, $q->expr('{} = DATE_FORMAT({}, "%Y-%m-%d")',['dates.date', 'r.created_at']));
$q -> where($q->expr('{} between [] and []',['date','2015-01-01','2015-02-01']);
```

## Implementing IF expressions

Yii query builder is having trouble with supporting complex expressions too described by http://stackoverflow.com/q/23108065/204819:

```
SELECT
  redeemedCodes.user_id AS user_id,
  SUM(redeemedCodes.school_points) AS reportingTotalPoints, 
  IF(
    orderProduct.subject_message_link = 1 AND orderProduct.message != '',
    CONCAT(subject.subject_name, ' ', orderProduct.message),
    subject.subject_name
  ) AS reportingSubjectName 
FROM
  `redeemed_codes` `redeemedCodes`
```

With DSQL you have some awesome tools at your disposal to avoid raw expressions and create
query in a consistent way:

```
$q = $c->dsql()->table('redeemed_codes', 'redeemedCodes');
$q->field('redeemedCodes.user_id', 'user_id');
$q->field('sum(redeemedCodes.school_points)', 'reportingTotalPoints');
$q->field(
  $q->expr('IF([], CONCAT({}," ",{}), {})',
    [
      $q->andExpr()
          ->where('orderProduct.subject_message_link',1)
          ->where('orderProduct.message',!=,''),
      'subject.subject_name', 'orderProduct.message',
      'subject.subject_name'
    ]
  ), 'reportingSubjectName');
```

## Symfony query builder conditions

Yet another developer is in trouble and has to resort to raw queries in http://stackoverflow.com/questions/10290431/symfony2-query-builder-in-a-complex-way to build:

```
SELECT
  SUM(t.totaltime) AS total_time, u.id,
  u.first_name, u.last_name, u.username, d.departmentName
FROM
  t
LEFT JOIN
  t.noteBy AS u
LEFT JOIN
  u.employeeDepartment AS d
WHERE
  t.noteBy = u.id
  AND u.employeeDepartment = :dep
  AND t.daydate BETWEEN :start AND :end
  AND u.parentcompany = :pid
HAVING
  total_time > 0
```

With DSQL this can be built awesomely:

```
$q = $c->dsql()->table('t');
$q->field('sum(t.totaltime)','total_time');
$q->field('u.id,u.first_name,u.last_name,u.username,d.departmentName');
$q->join('t.noteBy', false, 'cross', 'u');
$q->join('u.employeeDepartment', false, 'cross', 'd');
$q->where('t.noteBy=u.id');
$q->where('u.employeeDepartment', $department);
$q->where($q->expr('t.daytime between [] and []'), [$start, $end]);
$q->where('u.parentcopmany', $pid);
```


## Composing sub-queries for where-in condition

Executing query where field matches sub-select. Not many query builders support this, but some that do, typically use closure: http://stackoverflow.com/a/16815955/204819.

DSQL uses a different approach and defines sub-select as a separate object:
```
function getUserWithOrders($c)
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

The awesomeness of approach used by DSQL is ability to "modify" your sub-query just while the main query is being created:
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
