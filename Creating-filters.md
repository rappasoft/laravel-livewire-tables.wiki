Creating filters is not required, and the filters box will be hidden if none are defined.

To create filters, you return an array of `Filter` class objects from the `filters()` method.

Currently, there is only one type of filter, and that is a select box.

There are two steps to making a filter:

1. Adding the `Filter` object to `filters`.
2. Specifying how that filter acts on the `query`.

### 1. Adding the `Filter` object to `filters`.

```php
public function filters(): array
{
    return [
        'type' => Filter::make('User Type')
            ->select([
                '' => 'Any',
                User::TYPE_ADMIN => 'Administrators',
                User::TYPE_USER => 'Users',
            ]),
        'active' => Filter::make('Active')
            ->select([
                '' => 'Any',
                'yes' => 'Yes',
                'no' => 'No',
            ]),
    ];
}
```

The keys of the options you supply will be validated on select to make sure they match one of the options on the backend, otherwise it will be changed to `null` for safety.

### 2. Specifying how that filter acts on the `query`.

To apply the filter in your query, you first check its existence, and then just append some constraints.

```php
public function query(): Builder
{
    return User::query()
        ->when($this->getFilter('type'), fn ($query, $type) => $query->where('type', $type))
        ->when($this->getFilter('active'), fn ($query, $active) => $query->where('active', $active === 'yes'));
}
```

As you can see we are just using the built-in Eloquent when method to check existence of our filter, and then apply the query.

**Note:** `$this->getFilter('filter')` is a helper that amounts to `$this->filters['filter'] ?? null`.