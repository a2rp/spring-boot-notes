# 08. JSON, DTOs, and Response Design

## Learning goals

This chapter explains how Spring converts JSON to Java and back, why APIs use DTOs, how to design separate input and output models, and how to avoid exposing persistence details to clients.

## JSON is the shape exchanged over HTTP

JSON represents objects, arrays, strings, numbers, booleans, and null. A book object might be:

~~~json
{
  "id": 42,
  "title": "Dune",
  "author": "Frank Herbert",
  "available": true
}
~~~

The client sends a JSON request body with a `Content-Type: application/json` header. Spring's configured message converter reads the bytes and converts the JSON into a Java object. On the way out, Spring serializes the Java return value to JSON. You usually do not parse JSON manually in a controller.

## What is a DTO?

A DTO (data transfer object) is a simple type used to transfer data across a boundary, such as an HTTP API. It is not necessarily a database entity. Use an input DTO that lists what a client is allowed to send and an output DTO that lists what the API promises to return.

~~~java
public record CreateBookRequest(String title, String author) {}

public record BookResponse(long id, String title, String author) {}
~~~

The create request intentionally has no `id`; the server/database chooses it. The response includes an ID because the client needs to refer to the new resource. If the entity also contains an internal `costPrice`, the DTO can omit it.

## Create a DTO from a request

~~~java
@RestController
@RequestMapping("/api/books")
class BookController {
    private final BookService books;

    BookController(BookService books) {
        this.books = books;
    }

    @PostMapping
    ResponseEntity<BookResponse> create(@RequestBody CreateBookRequest request) {
        BookResponse created = books.create(request);
        URI location = URI.create("/api/books/" + created.id());
        return ResponseEntity.created(location).body(created);
    }
}
~~~

The controller accepts JSON as a `CreateBookRequest`. The service applies rules and saves the data. The service returns a response type, and the controller returns status 201, a Location header, and a JSON body.

## Map deliberately

Convert an entity to a DTO in a service or a dedicated mapper:

~~~java
BookResponse toResponse(Book entity) {
    return new BookResponse(
        entity.getId(),
        entity.getTitle(),
        entity.getAuthor()
    );
}
~~~

This small conversion is explicit and easy to review. Larger applications may use a mapping library, but generated mapping still needs tests. Avoid returning JPA entities directly: entity fields are storage details, relationships can be lazy, and JSON serialization can accidentally expose private fields or produce recursive graphs.

## Design stable responses

Keep names clear and consistent. Use `createdAt` consistently rather than returning different spellings in different endpoints. Use arrays for simple lists; for paginated responses, return an object such as:

~~~json
{
  "items": [{"id": 42, "title": "Dune", "author": "Frank Herbert"}],
  "page": 0,
  "size": 20,
  "totalItems": 1
}
~~~

Do not include Java exception messages or internal SQL in ordinary responses. Model an error separately as a stable API contract. When changing an existing API, adding an optional field is generally safer than renaming or removing a field that clients may already use.

## Exercises

1. Why should CreateBookRequest omit a generated database ID?
2. Why might BookResponse omit an entity's internal `costPrice` field?
3. Which header tells Spring that the incoming body is JSON?
4. Where should an entity-to-response mapping happen?
5. What risk appears when a REST controller returns a JPA entity with lazy relationships?

### Answers

1. The server should own identity assignment; accepting IDs from clients can create conflicts or allow unauthorized choices.
2. It may be confidential or irrelevant to the public API.
3. `Content-Type: application/json`.
4. In a service or dedicated mapper, depending on the application's structure.
5. Serialization may trigger database access unexpectedly, fail after the transaction closes, or produce a recursive/insecure response.

## Challenge: add an optional summary

Add an optional summary to book creation and return it to clients. Keep the database entity private from the API. Describe two tests.

### Challenge answer

Add a `String summary` component to `CreateBookRequest` and `BookResponse`. Map it deliberately between request, entity, and response. One test should create a book with a summary and verify the returned JSON contains it. A second should omit summary and verify the chosen null/omitted behavior. Decide whether the field is nullable or has a default, and document that contract.

## Key takeaways

- Spring converts JSON request bodies to Java objects and return values to JSON.
- DTOs define public input/output independently of database entities.
- The server assigns generated identity and controls which fields leave the application.
- Explicit mapping makes API changes and security review easier.
- Treat field names, nullability, and status codes as a contract with clients.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
