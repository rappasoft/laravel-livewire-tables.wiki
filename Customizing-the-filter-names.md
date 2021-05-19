When selecting filters, by default the component will use the filter text to render the filter pill selection above the table.

If you don't like the way the component decided to do this, you may override the actual titles of these pills using a component property:

```php
public array $filterNames = [
    'type' => 'User Type',
    'active' => 'User Status',
];
```
