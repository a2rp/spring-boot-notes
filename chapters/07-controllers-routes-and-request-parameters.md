# 07. Controllers, Routes, and Request Parameters

## Learning goals

A controller is the edge of the application where HTTP becomes Java. This chapter explains how Spring maps paths and methods to Java methods, how to read path variables and query parameters, how to accept a body, and how to return statuses and headers.

## Start with a controller class

~~~java
@RestController
@RequestMapping("/api/books")
class BookController {
    private final BookService books;

    BookController(BookService books) {
        this.books = books;
    }

    @GetMapping("/{id}")
    BookView findOne(@PathVariable long id) {
        return books.findOne(id);
    }
}
~~~

`@RestController` registers a Spring web component. `@RequestMapping` on the class provides a shared path prefix. `@GetMapping` handles only the matching HTTP method. `@PathVariable` takes the `{id}` path segment and converts it to a Java `long`. If a client sends text where a number is expected, Spring returns a client error rather than passing a malformed value to the service.

## Read query parameters

Query parameters are useful for optional filters, sorting, and pagination:

~~~java
@GetMapping
List<BookView> search(
        @RequestParam(required = false) String title,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) {
    return books.search(title, page, size);
}
~~~

This method can receive `GET /api/books`, `GET /api/books?title=java`, or `GET /api/books?page=1&size=10`. Defaults prevent a missing parameter from becoming null for page and size. You should still validate limits: page should be nonnegative and size should have a safe maximum.

Use `@RequestHeader` for a header such as a request correlation ID. Use `@RequestBody` when the client sends JSON, usually with POST, PUT, or PATCH. Validation of a request body appears in Chapter 09.

## Return an appropriate response

For a simple read, returning a DTO lets Spring serialize it to JSON with status 200. For a create, `ResponseEntity` can set status and headers:

~~~java
@PostMapping
ResponseEntity<BookView> create(@Valid @RequestBody CreateBookRequest request) {
    BookView created = books.create(request);
    URI location = URI.create("/api/books/" + created.id());
    return ResponseEntity.created(location).body(created);
}
~~~

`ResponseEntity.created(location)` returns 201 Created and a Location header. For delete, a service can perform the operation and the controller can return `ResponseEntity.noContent().build()` for 204 No Content. If a book does not exist, allow a meaningful exception to become 404 through centralized error handling rather than returning a fake empty DTO.

## Keep controllers thin

A controller should translate HTTP input into a call and translate the result into an HTTP response. It should not contain SQL, password rules, complex pricing, or multi-step business decisions. Put use-case rules in a service. This separation is useful because the service can also be called from a scheduled job or tested directly.

Avoid one giant controller with every endpoint. Group routes by resource or feature. Use clear URL names and keep the public API predictable. Do not expose internal Java class names in the route design.

## Common mapping mistakes

- Missing the leading slash in a route can make it confusing; use clear absolute paths such as `/api/books`.
- Mapping the same method and path twice may cause an ambiguous mapping error during startup.
- Forgetting `@PathVariable` or `@RequestParam` leaves Spring without an explicit binding rule.
- Accepting a persistence entity directly as `@RequestBody` can let clients set internal fields.
- Returning null for a missing resource often produces unclear output; return a deliberate 404.

## Exercises

1. Which annotation reads the `42` in `/api/books/42`?
2. Which annotation reads `?author=LeGuin`?
3. What should a successful create normally return, and which header is useful?
4. Where should duplicate-ISBN rules live?
5. Why validate pagination size even if it is an integer?

### Answers

1. `@PathVariable`.
2. `@RequestParam`.
3. `201 Created`, preferably with a Location header for the new resource.
4. In the service, backed by a database uniqueness constraint where appropriate.
5. A huge page size can consume excessive database, memory, and network resources.

## Challenge: add search and detail routes

Create `GET /api/books/{id}` and `GET /api/books?author=...`. Detail should return one book or 404; search should allow the author filter to be omitted.

### Challenge answer

Use a `@GetMapping("/{id}")` method with `@PathVariable long id`, delegate to `BookService.findOne(id)`, and let a not-found exception be handled as 404. Use another `@GetMapping` method with `@RequestParam(required = false) String author`; delegate to `BookService.searchByAuthor(author)`. The service decides what an omitted or blank filter means. Test the status and JSON result through an HTTP slice test once you reach the testing chapter.

## Key takeaways

- Controllers translate HTTP data to application calls and responses.
- Use path variables for resource identity and query parameters for filters/options.
- Return deliberate HTTP statuses and headers, especially for create and delete.
- Keep business rules in services and use DTOs for public request/response shapes.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html); [Spring REST service guide](https://spring.io/guides/gs/rest-service)
