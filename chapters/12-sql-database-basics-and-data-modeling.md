# 12. SQL Database Basics and Data Modeling

## Tables, rows, and keys

A relational database stores data in tables. Each row is one record; each column has a type and meaning. A primary key identifies a row. A foreign key links one table to another. Constraints protect data even when the application has a bug.

~~~sql
CREATE TABLE book (
    id BIGINT PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    isbn VARCHAR(20) UNIQUE
);
~~~

NOT NULL requires a value; UNIQUE prevents duplicates. Choose column types and constraints based on the data rule. An API check is friendly, but the database should also protect critical invariants because multiple requests can race.

A one-to-many relationship could mean one author has many books. Store an author_id foreign key in book. Start with simple relationships; mapping every relation eagerly can cause slow queries or huge responses.

## Exercises and answers

1. What is a primary key? Answer: a column or set of columns that uniquely identifies each row.
2. What does a foreign key do? Answer: it links a row to a referenced row in another table.
3. Why use a UNIQUE constraint for ISBN? Answer: it prevents duplicate ISBN values even if two requests arrive at once.

## Challenge: model a reading list

A reader can save many books; a book can be saved by many readers. Answer: use reader and book tables plus a join table such as saved_book(reader_id, book_id), with foreign keys and a composite unique key so one reader cannot save the same book twice.
