A column is either sortable or not.

**Note:** Sorting columns are stackable, so if you click multiple column headers, then the query and sorting pills will reflect that.

For example:
```sql
->orderBy('name', 'asc')->orderBy('email', 'desc')...
```

You can make a column sortable by adding the sortable() method to the column:

```php
Column::make('Type')
    ->sortable()
```

If you would like more control over the sort behavior of a specific column, you may pass a closure:

```php
Column::make(__('Address'))
    ->sortable(function(Builder $query, $direction) {
        return $query->orderBy(UserAttribute::select('address')->whereColumn('user_attributes.user_id', 'users.id'), $direction);
    })
```