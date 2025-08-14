# Schema Builder

The schema builder provides a programmatic way to define and modify database tables.
Example:
```php
Schema::create('users', function($table) {
    $table->id();
    $table->string('name');
});
```
