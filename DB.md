# Resonant Core DB Class

You can read the [source code](https://github.com/resonantcore/lib/blob/master/src/DB.php) for this class to stay up-to-date on any new features or enhancements we add in the future. Like every other class in our libraries, we only support PHP 5.6.x

## Motivation 

Parametrized queries are a wonderful security feature, but we've found that refactoring legacy (PHP4 era) code to use PDO tends to be unclean. For example:

```php
mysql_connect(/* stuff */);
mysql_select_db(/* stuff */);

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
use \Resonantcore\Lib as Resonant;
$db = new Resonant\DB(/* */);

foreach($db->q("SELECT id, name, extra FROM table WHERE col = ?", $tainted) as $r) {
    echo $r['id'] . "\t" . $r['name'] . "\t" . $r['extra'] . "\n";
}
```

Alternatively (slightly more verbose, functionally equivalent):

```php
use \Resonantcore\Lib as Resonant;
$db = new Resonant\DB(/* */);

foreach($db->dbQuery("SELECT id, name, extra FROM table WHERE col = ?", [
        $tainted
    ]) as $r) {
    echo $r['id'] . "\t" . $r['name'] . "\t" . $r['extra'] . "\n";
}
```

## Methods

### `col($statement, ...$params)`

Variadic alias for `$this->single($statement, $params)`.

* `$statement` (string) - statement to prepare for execution
* `...$params` (mixed, optional) - PHP will squash these into an array for you in PHP 5.6

Returns a string upon success, `false` on failure.

#### `dbQuery($statement, $params, $fetch_style)`

Perform a parametrized query by using prepared statements.

* `$statement` (string) - statement to prepare for execution
* `$params` (array, optional) - parameters to pass to prepared statement
* `$fetch_style` (int, optional) - PDO constant

Return a 2D array (`[ row, row, row ]`) on success, `false` on failure

#### `insert($table, $map)`

Generate and execute a parametrized `INSERT INTO` query following the SQL standard to insert a single record.

* `$table` (string) - table name
* `$map` (array) - `['column_name' => 'desired_value']`

#### `iterate($table, $func, $select, $sortby, $descending)`

Iterate through every row in a table, executing a callback for each row.

* `$table` (string) - Name of the table to operate on
* `$func` (function) - Execute this on every row
* `$sortby` (string, optional) - Which column to sort by
* `$descending` (boolean, optional) - Should we sort up or down?

#### `q($statement, ...$params)`

Variadic shorthand for `$this->dbQuery()`.

* `$statement` (string) - statement to prepare for execution
* `$params` (array, optional) - parameters to pass to prepared statement

Return a 2D array (`[ row, row, row ]`) on success, `false` on failure

#### `row($statement, ...$params)`

Use this when you only want a single array with a single row rather than an 2D array of rows.

* `$statement` (string) - statement to prepare for execution
* `$params` (array, optional) - parameters to pass to prepared statement

Return a 1D array (`[ column, column ]`) on success, `false` on failure

#### `sanitize($string)`

Manually escape data for insertion into an SQL query without appending/prepending apostrophes (`'`). **NOT RECOMMENDED FOR MOST USE CASES!** Use `$this->quote()` instead if you need to escape a string.

* `$string` (string) - string to escape

Returns a string.

#### `single($statement, $params)`

Return a single column from a PDO query.

* `$statement` (string) - statement to prepare for execution
* `$params` (array, optional) - parameters to pass to prepared statement

Returns a string upon success, `false` upon failure.

#### `update($table, $changes, $conditions)`

Generate and run an `UPDATE` query according to the SQL standard.

* `$table` (string) - table name
* `$changes` (array) - columns to change `['column_name' => 'desired_value']`
* `$conditions` (array) - conditions for the `WHERE` clause
