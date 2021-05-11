Currently, there is no way to set a default sort order from within the component itself because it would get applied all the time.

The current solution is to add it to the query string on the link that leads the users to the table:

i.e.

```php
route('frontend.user.index', ['sorts' => [COLUMN => DIRECTION]])
```

Example:

```php
route('frontend.user.index', ['sorts' => ['created_at' => 'desc']])
```

That way, the user is able to clear it or change it.