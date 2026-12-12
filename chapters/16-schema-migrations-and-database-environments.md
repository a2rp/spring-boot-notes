# 16. Schema Migrations and Database Environments

## Change schemas safely

A schema is the structure of tables and constraints. As an application evolves, use versioned migrations to change that schema in a repeatable way. Tools such as Flyway or Liquibase record which migrations have run.

~~~sql
-- Example migration: V2__add_book_author.sql
ALTER TABLE book ADD COLUMN author VARCHAR(120);
~~~

Migration files are ordered and should be committed with the application code. Do not edit an already-applied production migration; create a new migration that moves the schema forward. Keep local, test, and production database settings separate, while using the same migration history.

During learning, an in-memory database can make tests fast. Production should use a persistent database and credentials from a secret store. Avoid automatic schema recreation in production because it can destroy data.

## Example workflow

1. Create a migration for a new column.
2. Run the app against a disposable local database.
3. Verify both existing rows and new writes.
4. Commit the migration with the Java change.
5. Deploy so the migration tool applies the change.

## Exercises and answers

1. Should an applied migration be rewritten? Answer: no; add a new forward migration.
2. What records completed migration versions? Answer: the migration tool's schema history table.
3. Why not use create-drop in production? Answer: it can delete application data.

## Challenge: make a field optional

Add an author column without breaking old rows. Answer: first add the nullable column, deploy code that can read null, backfill data if needed, then add stricter constraints only after every row is valid. This staged approach reduces risky all-at-once changes.
