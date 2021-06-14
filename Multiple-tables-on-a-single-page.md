**Note: Multiple tables on a single page currently have many limitations, the only currently supported feature is pagination.**

----

When adding multiple tables to the same page, you will have issues with per page and pagination as they use the same keys. You can customize these values on a per-table basis so Laravel knows which page your switching, and so the component knows which 'per page' to remember for each table:

```php
// Change the page URL parameter for pagination
protected string $pageName = 'users';

// A unique name to identify the table in session variables
protected string $tableName = 'users';
```