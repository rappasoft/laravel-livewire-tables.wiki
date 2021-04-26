The default sort direction names are A-Z for ascending and Z-A for descending, you can overwrite these on a per column basis with the following class property:

```php
public array $sortDirectionNames = [
    'enabled' => [
        'asc' => 'Yes',
        'desc' => 'No',
    ],
];
```