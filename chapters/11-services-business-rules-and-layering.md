# 11. Services, Business Rules, and Layering

## Give each layer one job

A controller speaks HTTP. A service implements a use case and applies business rules. A repository reads and writes data. Keeping the jobs separate makes it easier to test and change the application.

~~~java
@Service
class BookService {
    private final BookRepository books;

    BookService(BookRepository books) {
        this.books = books;
    }

    BookView create(CreateBookRequest request) {
        String title = request.title().trim();
        if (title.isEmpty()) {
            throw new IllegalArgumentException("Title is required");
        }
        Book saved = books.save(new Book(title));
        return new BookView(saved.getId(), saved.getTitle());
    }
}
~~~

The web layer should validate request shape; the service should enforce business rules that matter regardless of which caller invokes it. Keep the repository behind the service so a controller does not become a database script.

## Example flow

POST /api/books arrives at a controller. The controller passes a validated DTO to BookService. The service applies rules, saves through BookRepository, and returns a response model. The controller chooses 201 Created and a Location header.

## Exercises and answers

1. Where should "book title must be unique" be enforced? Answer: in the service and with a database unique constraint.
2. Why not put SQL in a controller? Answer: it mixes HTTP concerns with persistence and makes reuse and testing harder.
3. What should a service return? Answer: a domain result or response model chosen by the application design, not necessarily a JPA entity.

## Challenge: add an update use case

Implement renameBook(id, newTitle). Answer: validate and trim the title, load the book or throw BookMissingException, update the entity, save it within the transaction, and return a BookView. Test both an existing id and a missing id.
