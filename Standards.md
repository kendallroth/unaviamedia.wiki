The following guidelines outline the development standards for this project:

## SQL

```sql
-- Create the posts table
CREATE TABLE posts (
    id           INT          AUTO_INCREMENT,
    title        VARCHAR(50)  NOT NULL UNIQUE,
    description  VARCHAR(150) NOT NULL,
    CONSTRAINT pk_posts
        PRIMARY KEY (id)
);

...

-- Create posts to categories membership table
CREATE TABLE posts_categories (
    post_id        INT,
    category_name  VARCHAR(25)
);

-- Add foreign key constraint to posts/categories membership table
ALTER TABLE posts_categories
ADD CONSTRAINT fk_posts_categories_posts
    FOREIGN KEY (post_id) REFERENCES posts(id)
ADD CONSTRAINT fk_posts_categories_posts
    FOREIGN KEY (category) REERENCES categories(name);

-- Select a list of posts with category names
SELECT p.id, p.title, p.description, c.categoryName
FROM posts AS p
    INNER JOIN categories AS c
        ON p.categoryId = c.id
WHERE p.published = 1;

-- Insert a post record
INSERT INTO posts
VALUES ( default, 'test-post', 'Test post', 'development' );
```

- Column names receive double quotations, values receive single quotations
- Value lists should have spaces inside the parentheses
- Alias prefixes should be used for all column names whenever they are necessary
- Foreign key constraints should be added separately (referential integrity)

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