# ORM Models

Marwa-DB includes an object-relational mapper for interacting with database tables as PHP objects.
Example:
```php
use Marwa\DB\ORM\Model;

class User extends Model {
    protected $table = 'users';
}

$user = User::find(1);
```
