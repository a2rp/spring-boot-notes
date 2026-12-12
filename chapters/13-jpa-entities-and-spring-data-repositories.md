# 13. JPA Entities and Spring Data Repositories

## Learning goals

This chapter connects Java objects to relational rows. You will learn what an entity is, why it needs an ID, how repository interfaces provide common operations, how to write a derived query, and why entities should not automatically become API responses.

## JPA and Hibernate in context

JPA (Jakarta Persistence) defines a standard way for Java applications to map objects to relational database tables. Hibernate is a common implementation. Spring Data JPA builds repository conveniences on top. These layers are related but not identical: JPA describes persistence mappings, Hibernate implements them, and Spring Data generates repository behavior.

Add the JPA/database dependencies through Initializr for the Spring Boot release you use. Configure a local database, or use an in-memory database for initial experiments. Never point a destructive learning example at important production data.

## Define an entity

~~~java
@Entity
@Table(name = "book")
class Book {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 120)
    private String title;

    @Column(nullable = false, length = 120)
    private String author;

    protected Book() {
        // Persistence provider constructor
    }

    Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    Long getId() { return id; }
    String getTitle() { return title; }
    String getAuthor() { return author; }
}
~~~

`@Entity` marks a persistent class. `@Table` chooses a table name. `@Id` marks the primary key. `@GeneratedValue` lets the database/provider generate it using the configured strategy. The protected no-argument constructor is available to the persistence provider; the public API should still create a valid Book through its application constructor. A `Long` can be null before insertion; a primitive `long` always has a default value of zero.

JPA annotations describe mapping, but they do not replace database migrations. Use a migration tool to create and evolve production schemas. During early learning, automatic schema creation can be convenient in a disposable database, but avoid automatic destructive schema behavior in production.

## Create a repository interface

~~~java
public interface BookRepository extends JpaRepository<Book, Long> {
    List<Book> findByTitleContainingIgnoreCase(String text);
    boolean existsByIsbn(String isbn);
}
~~~

The type arguments are the entity type and ID type. Spring Data creates a repository implementation at runtime. Common methods include `save`, `findById`, `findAll`, `count`, and delete methods. A derived query method is parsed from its name: `findByTitleContainingIgnoreCase` searches title text without case sensitivity. Use readable method names and write explicit queries when a derived name becomes difficult to understand.

## Use the repository through a service

~~~java
@Service
class BookService {
    private final BookRepository books;

    BookService(BookRepository books) { this.books = books; }

    BookResponse create(CreateBookRequest request) {
        Book saved = books.save(new Book(request.title(), request.author()));
        return new BookResponse(saved.getId(), saved.getTitle(), saved.getAuthor());
    }
}
~~~

The repository works with entities; the service maps the saved entity to a response DTO. This separation keeps database details from leaking into the HTTP contract. A repository `findById(id)` returns an `Optional<Book>` because the row might not exist. Handle the empty case explicitly and translate it to a meaningful not-found error.

## Relationships need care

JPA can map one-to-many, many-to-one, and many-to-many relationships. Start with the database model and the use cases before adding relationship annotations. A `ManyToOne` book-to-author relationship is often the owning side because the book row contains `author_id`. Fetching relationships lazily can prevent unnecessary queries, but serializing an entity after the persistence context closes can fail. Map the needed values to a DTO while data is available, or fetch the required projection explicitly.

## Exercises

1. What do `@Entity` and `@Id` indicate?
2. What do `JpaRepository<Book, Long>` type parameters mean?
3. Why is the entity ID a `Long` instead of a primitive `long` before save?
4. What does `findByTitleContainingIgnoreCase` suggest to Spring Data?
5. Why map a saved entity to a response DTO in the service?

### Answers

1. The class is persisted as a database entity, and the field identifies its row.
2. The entity type is Book and its ID type is Long.
3. A null value can represent “not assigned yet”; primitive long starts at zero.
4. Find rows whose title contains the supplied text without case sensitivity.
5. It keeps persistence fields and relationships out of the public API and avoids accidental lazy serialization.

## Challenge: implement a title search

Add an endpoint that searches book titles and returns only id, title, and author. Include tests for mixed-case matching and an empty result.

### Challenge answer

Declare `List<Book> findByTitleContainingIgnoreCase(String text)` in BookRepository. Add a service method that normalizes/validates the search input, calls the repository, and maps each entity into `BookResponse`. The controller accepts a query parameter and returns a list. A repository test should store a title such as `Dune Messiah`, search for `MESSIAH`, and verify the row is returned; then search for an unrelated term and verify the list is empty.

## Key takeaways

- JPA maps entities; Hibernate implements persistence; Spring Data creates repository support.
- Entities have identifiers and persistence-friendly constructors.
- Repositories provide common operations and derived queries.
- Put repository access behind services and map entities to DTOs.
- Treat relationships and schema changes deliberately; avoid exposing lazy entities directly.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/); [Spring Boot SQL data access](https://docs.spring.io/spring-boot/reference/data/sql.html)
