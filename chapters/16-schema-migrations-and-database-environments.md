# 16. Schema Migrations and Database Environments

## Learning goals

A database schema is the structure of tables, columns, keys, and constraints. As an application changes, that structure must change in a repeatable and safe way. This chapter explains versioned migrations, environment configuration, safe rollout order, and why production schemas should not be recreated automatically.

## Why migrations are better than manual changes

If a developer adds a column manually to a laptop database, a teammate and the production server may not get the same change. A migration is a versioned file in the repository that records one schema change. A migration tool such as Flyway or Liquibase applies migrations in order and tracks which versions have run.

An example Flyway-style filename is `V2__add_book_author.sql`:

~~~sql
ALTER TABLE book ADD COLUMN author VARCHAR(120);
~~~

The filename has a version and a description. Exact naming and location depend on the tool's conventions. Generate the correct dependency and folder structure for the version used in your project. Commit migration files with the application code so each deployment knows the database changes it needs.

## Migrations move forward

After a migration has run in a shared environment, do not edit it to make a different change. The migration tool may already have recorded its checksum and the production schema may already have changed. Add a new migration that moves the schema forward. If a rollout must be reversed, plan a safe forward fix or a deliberate rollback procedure; blindly running a reverse script can lose data.

For example, to add a required column safely to a table with existing rows:

1. Add the new column as nullable.
2. Deploy code that can read both old and new rows.
3. Backfill a value for existing records.
4. Verify that no rows remain without a value.
5. Add the NOT NULL constraint in a later migration.

This staged pattern is safer than adding a required field in one step when old rows cannot satisfy it.

## Separate environments safely

The application can use different database URLs in development, tests, and production, but the migration history should remain consistent. A local profile can point to a disposable developer database. Tests can use an isolated database. Production credentials should come from a protected environment or secret manager, not a committed properties file.

Use configuration properties or environment variables for URL, username, password, and pool settings. Never point a test suite at a production database. Before a migration runs in production, inspect its SQL, test it against representative data, consider lock duration, and back up data according to the operational policy.

## Keep ORM schema behavior controlled

JPA/Hibernate can generate or update a schema in some configurations. That can help with disposable examples, but production should use a controlled migration history. Avoid `create`, `create-drop`, or automatic update behavior in production because it may drop or alter important data unexpectedly. Let migrations define schema evolution; use ORM mapping to describe how Java types correspond to the schema.

## Exercises

1. Why commit migration files with application code?
2. Should you edit an already-applied migration to fix production? Why?
3. Why add a new required column in stages when old rows exist?
4. Where should production database credentials be stored?
5. Why is a test database required instead of pointing tests at production?

### Answers

1. It lets every environment apply the same schema changes in a known order.
2. No. Shared environments may have already applied it; a new forward migration keeps histories consistent.
3. Existing rows need a value, and code versions during deployment may overlap; staging allows safe backfill and verification.
4. A protected deployment setting or secret manager, not Git.
5. Tests can modify or delete data and should be isolated from real user records.

## Challenge: add an optional summary safely

An existing book table has many rows. Add an optional summary first, then later make it required. Describe the migration and deployment sequence.

### Challenge answer

Create a migration that adds a nullable `summary` column. Deploy code that accepts and reads the new field while old rows still contain null. If the business rule requires a value, backfill a useful value for every old row. Verify the backfill, then create another migration adding `NOT NULL`. Only after every running application version can provide summary should the constraint be applied. Test the steps on a copy of representative data and estimate any locking before production rollout.

## Key takeaways

- A migration is a versioned, repeatable schema change stored with the application.
- Treat applied migrations as immutable and add new forward migrations.
- Stage risky changes around existing rows and rolling deployments.
- Keep database credentials and production data out of source control and tests.
- Let migration tools control production schema changes.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/); [Spring Boot SQL data access](https://docs.spring.io/spring-boot/reference/data/sql.html)
