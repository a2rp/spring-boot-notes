# 13. JPA Entities and Spring Data Repositories

## Map a Java class to a table

JPA maps entity objects to relational rows. An entity needs an identifier and a no-argument constructor accessible to the persistence provider.

~~~java
@Entity
@Table(name = "book")
class Book {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 120)
    private String title;

    protected Book() {}

    Book(String title) { this.title = title; }
    Long getId() { return id; }
    String getTitle() { return title; }
}
~~~

Spring Data creates an implementation for a repository interface:

~~~java
interface BookRepository extends JpaRepository<Book, Long> {
    List<Book> findByTitleContainingIgnoreCase(String text);
}
~~~

The generic parameters mean entity type and ID type. Built-in methods include save, findById, findAll, and deleteById. Keep entity-to-DTO conversion deliberate. Returning entities directly can expose persistence details or trigger lazy-loading errors during JSON serialization.

For production, use schema migrations rather than relying on automatic table creation. During local learning, an in-memory database is useful.

## Exercises and answers

1. What does @Id identify? Answer: the entity's primary key.
2. What are the two JpaRepository type parameters? Answer: entity class and ID class.
3. Why avoid returning an entity from a REST controller? Answer: it couples API output to storage and can expose internal or lazy data.

## Challenge: search titles

Answer: add List<Book> findByTitleContainingIgnoreCase(String text) to the repository. Call it from a service and map each result to a BookView. Test with different capitalization and a term with no match.
