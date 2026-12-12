# 26. Capstone: Build a Complete Reading-List REST API

## Goal and requirements

Build a small service for managing books a reader wants to read. The capstone brings together controllers, DTOs, validation, services, Spring Data, migrations, security, tests, documentation, and deployment. Work in small steps and run tests after each step.

The API should support:

- Create a book with title, author, and optional ISBN.
- List books with pagination and optional title search.
- Read, update, and delete a book by ID.
- Return 404 for missing books, 400 for invalid input, and 409 for a duplicate ISBN.
- Store data in a relational database and evolve its schema with migrations.
- Require an authenticated editor for writes and protect management endpoints.
- Include tests for service rules, HTTP behavior, persistence, and access control.

## Step 1: generate the project

Use Spring Initializr to create a Maven project with a compatible Java and Spring Boot version. Add Spring MVC, validation, Spring Data JPA, a database driver for local development, database migration support, security, and testing dependencies. Add only the names provided by Initializr for the selected Boot version. Confirm `./mvnw test` (or `mvnw.cmd test` on Windows) works before adding features.

Create packages under a root such as `com.example.readinglist`: `web`, `service`, `data`, `config`, and `api`. Keep the application class in the root package so scanning finds all child packages.

## Step 2: define request and response DTOs

~~~java
public record CreateBookRequest(
    @NotBlank @Size(max = 120) String title,
    @NotBlank @Size(max = 120) String author,
    @Size(max = 20) String isbn
) {}

public record BookResponse(Long id, String title, String author, String isbn) {}
~~~

The request has no ID because the server creates it. The response includes the assigned ID. Validation annotations protect basic shape; duplicate ISBN is a state-dependent service rule and database constraint.

## Step 3: map the entity and repository

~~~java
@Entity
@Table(name = "book")
class Book {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 120)
    private String title;
    @Column(nullable = false, length = 120)
    private String author;
    @Column(length = 20, unique = true)
    private String isbn;

    protected Book() {}
    Book(String title, String author, String isbn) {
        this.title = title;
        this.author = author;
        this.isbn = isbn;
    }
    Long getId() { return id; }
    String getTitle() { return title; }
    String getAuthor() { return author; }
    String getIsbn() { return isbn; }
    void update(String title, String author, String isbn) {
        this.title = title;
        this.author = author;
        this.isbn = isbn;
    }
}
~~~

~~~java
interface BookRepository extends JpaRepository<Book, Long> {
    boolean existsByIsbn(String isbn);
    boolean existsByIsbnAndIdNot(String isbn, Long id);
    Page<Book> findByTitleContainingIgnoreCase(String title, Pageable pageable);
}
~~~

Use a migration to create the table and unique ISBN constraint. Mapping annotations describe persistence; migrations define the production schema. Decide whether blank ISBN means null or empty and normalize it consistently before save.

## Step 4: implement use cases in a service

The service should normalize text, check duplicate ISBN, save records, and map entities to DTOs. A create operation can check `existsByIsbn` and translate a conflict into `DuplicateIsbnException`; the database unique constraint remains essential for race safety. A read operation loads by ID or throws `BookNotFoundException`. An update checks uniqueness excluding the current ID. A delete verifies the record exists before removal.

Use `@Transactional` on service operations that need atomic database behavior. Keep external network calls outside a database transaction. Use a read-only transaction for read use cases where the persistence setup supports it and it improves clarity.

## Step 5: expose HTTP routes

~~~java
@RestController
@RequestMapping("/api/books")
class BookController {
    private final BookService books;
    BookController(BookService books) { this.books = books; }

    @PostMapping
    ResponseEntity<BookResponse> create(@Valid @RequestBody CreateBookRequest request) {
        BookResponse created = books.create(request);
        URI location = URI.create("/api/books/" + created.id());
        return ResponseEntity.created(location).body(created);
    }

    @GetMapping("/{id}")
    BookResponse get(@PathVariable Long id) { return books.get(id); }

    @DeleteMapping("/{id}")
    ResponseEntity<Void> delete(@PathVariable Long id) {
        books.delete(id);
        return ResponseEntity.noContent().build();
    }
}
~~~

Add list/search and PUT update methods following the same pattern. Keep controller code focused on HTTP. A `@RestControllerAdvice` should convert not-found, duplicate, and validation failures into stable JSON error bodies.

## Step 6: add security and tests

Require authentication for the API and editor permission for write methods. Use a supported password encoder or identity provider; never store plain passwords. Protect Actuator endpoints. Write unit tests for title normalization and duplicate rules, web-slice tests for status/body/Location, repository tests for search and uniqueness, and security tests for anonymous/reader/editor access. Use an isolated test database and test migrations from an empty schema.

## Step 7: run and verify

Run the app with a local profile and database. Use curl or an API client:

~~~sh
curl -i -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Dune","author":"Frank Herbert","isbn":"9780441172719"}'
~~~

Expect 201 and a Location header. GET that URL and verify persisted data. Try a blank title (400), a duplicate ISBN (409), an unknown ID (404), and a write request without the required role (401 or 403 depending on authentication state). Then run all tests and package the app.

## Exercises and answers

1. Which layer checks duplicate ISBN? Answer: the service for a friendly response, backed by a database unique constraint.
2. Why does the create DTO omit `id`? Answer: the server assigns identity.
3. Which status should a successful create return? Answer: 201 Created with a Location header.
4. What should the capstone test for a reader trying to delete a book? Answer: the access policy should deny it, commonly with 403 for an authenticated reader.

## Challenge: add ownership

Change the API so each reader can manage only their own saved books. What must change in the model and checks?

### Challenge answer

Associate each book/list entry with an owner identity derived from the authenticated principal, not from a client-supplied owner ID. On every read, update, and delete, load the record and verify the owner matches the principal. Add repository queries scoped by owner where practical, and ensure create assigns the current principal. Test that one reader cannot view or change another reader's record. Return a deliberate 404 or 403 according to the API's privacy policy.

## Completion checklist

- [ ] Request DTOs validate input and do not expose entity internals.
- [ ] Service rules and database constraints agree.
- [ ] Migrations create and evolve the schema safely.
- [ ] Errors have stable status codes and safe response bodies.
- [ ] Security checks reads/writes according to the documented policy.
- [ ] Unit, web, persistence, and security tests pass.
- [ ] The README/API docs show requests, responses, and local setup.
- [ ] Secrets are external and the packaged app starts successfully.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring REST service guide](https://spring.io/guides/gs/rest-service); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
