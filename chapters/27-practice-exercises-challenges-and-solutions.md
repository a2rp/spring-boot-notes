# 27. Practice Exercises, Challenges, and Solutions

## How to use this chapter

Try each question before reading its answer. Write down your reasoning, run a small example, and compare the observed result with your prediction. The set moves from basic concepts to a multi-layer feature. The answers are included so this repository can be used for self-study.

## Level 1: explain the basics

### Exercise 1: trace a request

A client calls `GET /api/books/12`. Describe the expected path through a layered Spring application.

**Answer:** The Spring Security filter chain first decides whether the request may continue. The controller receives the path variable 12 and calls a service. The service applies use-case rules and asks the repository to load the book. The service maps the entity to a response DTO. The controller returns it as JSON with 200. If no row exists, a not-found exception is translated to 404 by centralized advice.

### Exercise 2: choose a status

Choose a status for each case: blank title, missing book, unauthenticated request, authenticated reader forbidden from deleting, successful create.

**Answer:** Blank title: 400. Missing book: 404. Missing/invalid authentication: 401. Authenticated but forbidden: 403. Successful create: 201, preferably with Location.

### Exercise 3: choose the layer

Where should these responsibilities go: parse a URL, enforce maximum borrowing count, query a row, prevent a duplicate ISBN permanently?

**Answer:** The controller parses the URL. The service enforces the borrowing rule. The repository queries the row. The service checks for a duplicate and the database unique constraint prevents duplicates under concurrency.

## Level 2: inspect behavior and edge cases

### Exercise 4: DTO design

A database entity has `id`, `title`, `ownerId`, `internalNotes`, and `createdAt`. Which values should a public create request contain?

**Answer:** Only fields the client is allowed to choose, such as title. The server should derive ownerId from the authenticated principal and generate id/createdAt. internalNotes should not be client-controlled unless there is an explicit feature and authorization rule.

### Exercise 5: configuration safety

The app needs a database password. Where should it be stored for local development and production?

**Answer:** Use an environment variable or ignored local secret file for development, and a protected platform setting or secret manager in production. Never commit it. If it has been pushed, rotate it because the old value may remain in Git history.

### Exercise 6: migration order

An old table has 100,000 rows. You need to add a required `category` column. Why might a single `NOT NULL` migration fail, and what is safer?

**Answer:** Existing rows have no category, so the database cannot satisfy the constraint. Add a nullable column first, deploy code that tolerates it, backfill values, verify all rows, then add NOT NULL in a later migration. Test on representative data and check locking/rollout behavior.

### Exercise 7: retry decision

A payment request times out. Should the client immediately submit a new payment request?

**Answer:** Not blindly. The server may have charged the customer but the response could be lost. Query the operation status or repeat with the same idempotency key so the service recognizes one logical payment.

## Level 3: design a feature

### Exercise 8: add a book-search endpoint

Design `GET /api/books?title=dune&page=0&size=10`. List validation, layers, and response contents.

**Answer:** The controller binds title, page, and size. Validate page >= 0 and size between 1 and a documented cap. The service trims/normalizes the term, builds a pageable request, and applies any business rules. The repository runs a parameterized case-insensitive title query. Return a response DTO page with items and pagination metadata; do not expose JPA entities. Test normal results, no match, invalid page, size over the limit, and deterministic sorting.

### Exercise 9: test the create flow

Plan tests for creating a book with a valid title, a blank title, and a duplicate ISBN.

**Answer:** A service unit test verifies mapping and duplicate behavior with a fake/mock repository. A web-slice test posts valid JSON and checks 201, body, and Location; it posts blank title and checks 400 with a field error. A repository/integration test verifies the database unique constraint. A service or integration test verifies the duplicate is translated to a safe 409 response.

### Exercise 10: secure book deletion

Only editors can delete books. What should the API check and what tests should exist?

**Answer:** Authenticate the caller, require the editor authority for the delete route, then verify the requested book exists. If ownership applies, verify it against the authenticated principal, not a client-supplied owner ID. Test anonymous, reader, editor, unknown book, and non-owner editor cases. Return documented statuses and a safe error body.

## Final challenge: review a proposed endpoint

A developer proposes `GET /deleteBook?id=12`, accepts a JPA entity as the request body, stores passwords in a properties file, catches every exception and returns 200 with the exception message, and returns all rows from `findAll()`. Identify at least five issues and propose fixes.

### Challenge answer

1. Use `DELETE /api/books/12`, not a state-changing GET.
2. Do not accept a persistence entity; define a DTO containing only allowed input.
3. Keep secrets out of committed properties; use protected environment configuration and rotate exposed credentials.
4. Do not catch every exception and return 200; map expected errors to deliberate statuses and use centralized advice.
5. Do not return raw exception messages; use stable safe error bodies and log details privately.
6. Do not load an unbounded table; paginate and cap page size.
7. Protect the delete route with authentication and authorization.
8. Add service and repository tests, including missing-resource and access-control cases.

## Self-review checklist

- [ ] Can I explain why a class belongs in the controller, service, or repository?
- [ ] Can I design a request DTO and response DTO without exposing entity internals?
- [ ] Do my invalid inputs produce helpful 4xx responses?
- [ ] Are database changes versioned and protected by constraints?
- [ ] Are credentials, uploads, and management endpoints handled safely?
- [ ] Do tests cover normal, boundary, and failure behavior?
- [ ] Can I package and run the app using configuration outside the artifact?

If any item is unclear, revisit the linked chapter and build a tiny example before moving on.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot); [Spring guides](https://spring.io/guides)
