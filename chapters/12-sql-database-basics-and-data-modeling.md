# 12. SQL Database Basics and Data Modeling

## Learning goals

Spring Data can generate common queries, but a useful application still needs a sound data model. This chapter introduces tables, rows, columns, primary keys, foreign keys, constraints, joins, and indexes so the persistence examples have a clear foundation.

## Tables store related records

A relational database stores data in tables. Each row is one record, and each column has a name and type. A simple book table might look like this:

~~~sql
CREATE TABLE book (
    id BIGINT PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    author VARCHAR(120) NOT NULL,
    isbn VARCHAR(20) UNIQUE
);
~~~

`BIGINT` is a large integer, `VARCHAR(120)` is bounded text, and `PRIMARY KEY` identifies a row. `NOT NULL` requires a value. `UNIQUE` prevents duplicate ISBN values. Use database constraints as durable rules, not only as documentation.

An application might create a book with:

~~~sql
INSERT INTO book (id, title, author, isbn)
VALUES (1, 'Dune', 'Frank Herbert', '9780441172719');
~~~

Read it with:

~~~sql
SELECT id, title, author FROM book WHERE id = 1;
~~~

Filter with `WHERE`, sort with `ORDER BY`, and limit returned rows using the database's supported syntax. Avoid selecting every column when a query only needs a few.

## Keys connect tables

A primary key uniquely identifies a row. A foreign key points to a primary key in another table. Suppose one author can write many books:

~~~sql
CREATE TABLE author (
    id BIGINT PRIMARY KEY,
    name VARCHAR(120) NOT NULL
);

CREATE TABLE book (
    id BIGINT PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    author_id BIGINT NOT NULL,
    CONSTRAINT fk_book_author
      FOREIGN KEY (author_id) REFERENCES author(id)
);
~~~

The book row stores `author_id`, so the database can ensure the referenced author exists. A join combines related rows:

~~~sql
SELECT book.title, author.name
FROM book
JOIN author ON book.author_id = author.id;
~~~

For a many-to-many relationship, such as readers saving many books and each book being saved by many readers, use a join table with two foreign keys. A composite unique constraint on `(reader_id, book_id)` prevents one reader from saving the same book twice.

## Model data to avoid duplication

If an author's name is copied into every book row, correcting that name requires updating many rows. Store the author once and refer to it by key. This is a basic normalization idea: keep each fact in an appropriate place and link related facts. Do not over-normalize a simple model without a reason, but avoid needless duplicate sources of truth.

## Constraints protect important rules

Useful constraints include:

- `NOT NULL` for required values.
- `UNIQUE` for values that must not repeat.
- `CHECK` for a range or simple condition, when supported and appropriate.
- `FOREIGN KEY` for valid relationships.

The service should check data and return a useful error, while the database remains the final guard against concurrent requests or other writers. For example, two requests may both check that an ISBN is free; a unique constraint ensures only one can save it.

## Indexes and query cost

An index helps a database find rows without scanning every row, similar to an index in a book. A primary key normally has an index. Add indexes for frequently filtered or joined columns after examining real query patterns. An index consumes storage and adds work to inserts and updates, so indexing every column is not free. A unique constraint commonly creates an index as part of its enforcement.

## Exercises

1. What makes a primary key different from an ordinary column?
2. Which table should store `author_id` for a one-author-to-many-books relationship?
3. What does a foreign key protect?
4. Why might copying an author's name into every book row be inconvenient?
5. Why should every column not be indexed automatically?

### Answers

1. The primary key uniquely identifies each row and is the target of references.
2. The `book` table stores the foreign key because each book refers to one author.
3. It prevents a row from referring to a missing related record, subject to the configured delete/update rules.
4. A correction must be applied in many places, which can leave inconsistent values.
5. Indexes use storage and make writes more expensive; add them based on query needs and measurements.

## Challenge: model readers saving books

Design tables so a reader can save many books and a book can be saved by many readers. Prevent duplicate saves and make both sides reference valid records.

### Challenge answer

Create `reader(id, name)` and `book(id, title)` tables, then a join table such as `saved_book(reader_id, book_id, saved_at)`. Make both IDs foreign keys, and use `PRIMARY KEY (reader_id, book_id)` or a unique constraint on the pair. This allows many readers per book and many books per reader while preventing duplicate pairs. Add an index in the access order used by the application, for example `(reader_id, saved_at)` if the common query lists a reader's latest saved books.

## Key takeaways

- Tables, rows, and typed columns store relational data.
- Primary keys identify rows; foreign keys connect rows across tables.
- Constraints protect critical invariants, including during concurrent writes.
- Joins combine related data; normalization reduces duplicated facts.
- Indexes speed selected reads but add storage and write costs.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/); [Spring Boot SQL data access](https://docs.spring.io/spring-boot/reference/data/sql.html)
