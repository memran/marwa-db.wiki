# Query Builder

The query builder provides a fluent interface for building SQL queries without writing raw SQL.
Example:
```php
$users = DB::table('users')->where('status', 'active')->get();
```
