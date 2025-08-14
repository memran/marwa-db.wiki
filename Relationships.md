# Relationships

The ORM supports defining relationships between models:
- hasOne
- hasMany
- belongsTo
- belongsToMany

Example:
```php
class User extends Model {
    public function posts() {
        return $this->hasMany(Post::class);
    }
}
```
