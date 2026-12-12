# 14. Queries, Pagination, and Sorting

## Learning goals

This chapter shows how to choose a repository query, avoid returning an unbounded table, add pagination and sorting, and test results. Pagination is both a user-experience feature and a way to limit database, memory, and network work.

## Choose the simplest query that explains the need

Spring Data can derive simple queries from repository method names:

~~~java
List<Book> findByAuthorIgnoreCase(String author);
List<Book> findByTitleContainingIgnoreCase(String text);
boolean existsByIsbn(String isbn);
~~~

These names are easy to read when the query is simple. If the method name becomes a sentence or the query needs joins and custom conditions, write an explicit query and test it. Do not concatenate untrusted input into SQL. Use parameters so the query engine treats user text as a value.

## Why pagination matters

Calling `findAll()` and returning every row may work with ten books. With a million rows it can consume memory, overload the database, and produce a response too large for the client. Ask for a bounded page instead.

~~~java
Page<Book> findByTitleContainingIgnoreCase(String title, Pageable pageable);
~~~

~~~java
Pageable pageRequest = PageRequest.of(
    pageNumber,
    pageSize,
    Sort.by(Sort.Direction.ASC, "title")
);
Page<Book> page = repository.findByTitleContainingIgnoreCase(term, pageRequest);
~~~

`PageRequest` is zero-based: page 0 is the first page. `Page` includes content and metadata such as total elements and total pages, which may require a count query. If the client only needs to know whether another page exists, a `Slice` can avoid some count-query work. Choose based on the API contract and measure real query behavior.

## Validate page input

Never trust a client-supplied page size. Require page >= 0 and set a maximum size such as 100. A size of 0, a negative page, or an extremely large size should produce 400 with a clear message. Set a documented default, for example page 0 and size 20.

When adding sort parameters, map accepted public names to known entity properties. Do not blindly pass arbitrary client input to a property path. An allow-list might accept `title` and `author` only. Sorting is not a place to accept SQL fragments.

## Return pagination metadata

A stable response can expose only the fields clients need:

~~~json
{
  "items": [
    {"id":12,"title":"Dune","author":"Frank Herbert"}
  ],
  "page": 0,
  "size": 20,
  "totalItems": 1,
  "totalPages": 1
}
~~~

Map each entity to a response DTO. Avoid exposing a framework Page object directly unless you deliberately want its serialized shape as part of your API contract.

## Query performance and indexes

The database needs a stable order for paging. Sorting by a non-unique column can cause records to shift between pages when values are equal; include a unique key as a tie-breaker, such as `title ASC, id ASC`. Indexes can help filters and sort operations, but the right index depends on the database and query. Inspect query plans and measurements before adding indexes everywhere.

Deep offset pagination may become costly for very large datasets. Cursor/keyset pagination uses the last-seen sort key and can be more efficient, but it requires a carefully designed stable ordering. Start with ordinary pages for learning and revisit cursor pagination when real scale needs it.

## Exercises

1. What page number is the first page for `PageRequest`?
2. Why should an API cap the page size?
3. What extra information does `Page` provide compared with a list?
4. Why is sorting by a non-unique title alone unstable across pages?
5. Why should a sort field be allow-listed?

### Answers

1. Page 0.
2. To limit query cost, memory use, and response size.
3. Page content plus metadata such as total pages and total elements.
4. Equal titles have no guaranteed relative order, so rows can move between requests; add a unique tie-breaker such as id.
5. Arbitrary property names can cause errors and expose unwanted query paths; allow only documented sort options.

## Challenge: implement safe paging

Create `GET /api/books?page=0&size=20&sort=title`. Reject invalid page/size values, allow title or author sorting, and return items plus total count. Describe boundary tests.

### Challenge answer

Bind the query parameters in the controller or a validated request object. Require page >= 0 and size between 1 and 100. Map sort values using an explicit switch: `title` maps to title, `author` maps to author, and anything else returns 400. Build a `Pageable` in the service/repository call and map the resulting content to DTOs. Test page -1, size 0, size 101, valid boundary sizes 1 and 100, an unknown sort value, and a normal second page. Assert that the response metadata matches the returned slice.

## Key takeaways

- Use derived query methods for simple searches and explicit queries for complex logic.
- Bound result sets with pagination and validate all client controls.
- Return a stable DTO instead of exposing persistence or framework response shapes accidentally.
- Define a deterministic sort order and allow-list client-visible sort fields.
- Measure query performance before adding indexes or advanced cursor pagination.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
