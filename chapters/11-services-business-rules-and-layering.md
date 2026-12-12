# 11. Services, Business Rules, and Layering

## Learning goals

This chapter explains why applications separate HTTP handling, use-case rules, and persistence. You will follow a create-book request through layers, decide where validation belongs, and write a service test.

## Give each part one responsibility

A web controller knows about HTTP: paths, request parameters, status codes, and DTOs. A service knows about application actions and business rules. A repository knows how to load and save records. A database stores durable data and enforces constraints.

~~~text
HTTP request -> Controller -> Service -> Repository -> Database
HTTP response <- Controller <- Service <- Repository <- Database
~~~

This structure is not a requirement to create dozens of classes. It is a way to keep unrelated concerns from becoming tangled. A controller should not write SQL. A repository should not decide which HTTP status to return. A service should not depend on Servlet request objects.

## Example: create a book use case

~~~java
@Service
class BookService {
    private final BookRepository books;

    BookService(BookRepository books) {
        this.books = books;
    }

    BookResponse create(CreateBookRequest request) {
        String title = request.title().trim();
        if (title.isEmpty()) {
            throw new IllegalArgumentException("Title is required");
        }
        if (books.existsByIsbn(request.isbn())) {
            throw new DuplicateIsbnException(request.isbn());
        }

        Book saved = books.save(new Book(title, request.author(), request.isbn()));
        return new BookResponse(saved.getId(), saved.getTitle(), saved.getAuthor());
    }
}
~~~

This example assumes the DTO, entity, and repository methods exist. The controller handles HTTP and request validation; the service applies a rule that depends on stored data; the repository performs the query and save. The database should also have a unique constraint for ISBN because two requests could check at the same time.

## Distinguish validation from business rules

Request-shape checks such as “title is not blank” or “quantity must be a positive integer” fit bean validation at the web boundary. Rules such as “this ISBN cannot already be registered,” “a member can borrow at most five books,” or “an account must have funds” belong in the service because they depend on application state. Constraints such as `NOT NULL` and `UNIQUE` belong in the database too, protecting data even if another application writes directly.

The same use case might later be triggered by an HTTP endpoint, a scheduled task, or a message consumer. Putting it in a service lets every entry point reuse the same rule instead of copying it into each controller.

## Keep dependencies pointed inward

The service can depend on a repository interface. The controller can depend on a service. Avoid a service that calls a controller or reads request-specific state from a global variable. Such reverse dependencies make the application difficult to test and change.

When a service constructor needs many unrelated dependencies, pause and ask whether the class has too many responsibilities. Splitting a large service by use case or feature is often better than hiding its dependencies.

## Test a service without web infrastructure

If BookService depends on a repository, construct it with a fake or mock repository and test behavior. For example, when `existsByIsbn` returns true, verify that the service throws `DuplicateIsbnException` and does not save another book. When it returns false, verify that the service saves and returns the expected response. This test does not need a server or database; a later repository integration test verifies the actual query.

## Exercises

1. Which layer chooses the HTTP response status?
2. Which layer enforces “a member can borrow at most five books”?
3. Why should the unique ISBN rule exist in both service logic and a database constraint?
4. A controller has 300 lines of pricing and stock calculations. What is a better home for that logic?
5. Why is it useful for a service not to depend on HTTP request classes?

### Answers

1. The controller/web layer.
2. The service, with database constraints where applicable.
3. The service gives a friendly result, while the database protects against concurrent requests and other writers.
4. Move the use-case rules into a service or focused domain component and leave HTTP translation in the controller.
5. The use case can be reused from tests, jobs, or other interfaces without requiring an HTTP request.

## Challenge: implement a rename use case

Add `renameBook(id, newTitle)`. It must reject a blank title, report a missing book, update and save the record, and return a response DTO. Describe tests.

### Challenge answer

The service should trim and validate the title first, load the book or throw `BookNotFoundException`, update its title, save if required by the persistence approach, and map the result to a response. Tests should cover a valid rename, blank input, and unknown ID. A repository integration test can verify the changed value is actually stored. Keep any HTTP status mapping in the controller advice, not in this service method.

## Key takeaways

- Controllers translate HTTP; services perform use cases; repositories persist data.
- Put state-dependent business rules in services and durable invariants in database constraints.
- Reuse the same service from multiple entry points instead of duplicating rules.
- Test service behavior with a fake or mock repository; test repository queries separately.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
