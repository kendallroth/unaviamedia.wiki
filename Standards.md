The following guidelines outline the development standards for this project:

## SQL

```sql
-- Select a list of posts with category names
SELECT p.id, p.title, p.description, c.categoryName
FROM posts AS p
    INNER JOIN categories AS c
        ON p.categoryId = c.id
WHERE p.published = 1;
```

- Column names receive double quotations, values receive single quotations
- Alias prefixes should be used for all column names whenever they are necessary

## PHP

```php
if ( $flags < 5 ) {
    //Execute
}

for ( $i = 0; $i < MAX; $i++ ) {
    //Execute
}
```

- `If` statements should have a space inside the logic check parentheses