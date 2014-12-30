# Resonantcore DB Class

You can read the [source code](https://github.com/resonantcore/lib/blob/master/src/DB.php) for this class to stay up-to-date on any new features or enhancements we add in the future.

## Motivation 

Parametrized queries are a wonderful security feature, but we've found that refactoring legacy (PHP4 era) code to use PDO tends to be unclean. For example:

```php
mysql_connect(/* */);
mysql_select_db(/* */);

$sql = mysql_query("SELECT id, name, extra FROM table WHERE col = '" . mysql_real_esape_string($tainted) . "'");
while($r = mysql_fetch_assoc($sql)) {
    echo $r['id'] . "\t" . $r['name'] . "\t" . $r['extra'] . "\n";
}
```

When we convert this to PDO, the code becomes a bit messier. To wit:

```php
$db = new PDO(/* stuff */);

$stmt = $dbh->prepare("SELECT id, name, extra FROM table WHERE col = ?");
if ($stmt->execute([$tainted])) {
    foreach ($stmt->fetchAll(PDO::FETCH_ASSOC) as $r) {
        echo $r['id'] . "\t" . $r['name'] . "\t" . $r['extra'] . "\n";
    }
}
```

We at Resonant Core believe in building secure-by-default APIs that empower developers to write less and do more. Cleaner code is easier to audit, after all. Our `DB` class extends the features of PDO but offers new methods to greatly simplify workflows. In our library, the same code can be written as follows:

```php
use \Resonantcore\Lib\DB as Resonant;
$db = new Resonant\DB(/* */);

foreach($db->q("SELECT id, name, extra FROM table WHERE col = ?", $tainted) as $r) {
    echo $r['id'] . "\t" . $r['name'] . "\t" . $r['extra'] . "\n";
}
```

## Methods

### `col($statement, ...$params)`

Variadic 

### `dbQuery($statement, $params)`

### `insert($table, $map)`

### `iterate($table, $func, $select, $sortby, $descending)`

### `q($statement, ...$params)`

### `row($statement, ...$params)`

### `sanitize($string)`

### `single($statement, $params)`

### `update($table, $changes, $conditions)`