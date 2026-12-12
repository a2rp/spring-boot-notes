# 08. JSON, DTOs, and Response Design

## Shape the public API

A DTO (data transfer object) describes data crossing the API boundary. It prevents clients from setting internal database fields and lets the public response evolve separately from storage.

~~~java
public record CreateBookRequest(String title, String author) {}
public record BookView(long id, String title, String author) {}
~~~

Spring's JSON support converts a JSON body into the request record and serializes the response record back to JSON. A request could be:

~~~json
{"title":"Dune","author":"Frank Herbert"}
~~~

Do not return an entity just because it is convenient. Entities may contain internal fields, lazy relationships, or persistence details that should not become part of the public API. Convert explicitly in a service or mapper:

~~~java
BookView toView(Book book) {
    return new BookView(book.getId(), book.getTitle(), book.getAuthor());
}
~~~

Use stable, clear names. For collections, return a JSON array or a wrapper that can later include pagination metadata. Avoid returning a successful status with a body that contradicts it.

## Exercises and answers

1. Why use separate request and response DTOs? Answer: clients should only send allowed data, and responses need not expose database details.
2. What converts a record to JSON? Answer: Spring's configured JSON message converter.
3. Should a client provide a generated database ID when creating a book? Answer: normally no; the server assigns it.

## Challenge: prevent over-posting

Let a client create a book without choosing its id. Answer: define CreateBookRequest without an id, create the entity in the service, save it, then return a BookView containing the generated id. Ignore or reject unknown client fields according to the API's chosen JSON policy.
