When clicking sortable column headers, the component will use the column name to text first to define the sorting pill in the UI.

If you don't like the way the name is rendered, you can overwrite it:

```php
public array $sortNames = [
    'email_verified_at' => 'Verification Status',
    '2fa' => 'Two Factor Authentication Status',
];
```
