There are multiple ways to apply searching to a column, but the easiest is using the built-in column searchable() method.

```php
Column::make('Type')
    ->searchable(),
```

You can also apply it to relationship columns:

```php
Column::make('Address', 'attributes.address')
    ->searchable(),
```

You can override the default search query using a closure:

```php
Column::make('Type')
    ->searchable(function (Builder $query, $searchTerm) {
        $query->orWhere(...);
    }),
```

For more advanced search abilities, take a look at the search filter wiki.