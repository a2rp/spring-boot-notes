# 14. Queries, Pagination, and Sorting

## Do not load every row

A small demo can return every book, but real tables grow. Pagination asks for one slice at a time. Spring Data uses Pageable and Page to carry the requested page, size, and sort order.

~~~java
Page<Book> findByTitleContainingIgnoreCase(
    String title, Pageable pageable);
~~~

Service example:

~~~java
Pageable page = PageRequest.of(pageNumber, pageSize,
    Sort.by("title").ascending());
Page<Book> result = repository.findByTitleContainingIgnoreCase(term, page);
~~~

Page numbers are commonly zero-based. Validate them: page must be zero or greater, and size should have a safe maximum such as 100. Return pagination metadata to clients, including total pages or whether another page exists. Never allow a client to provide arbitrary SQL or unchecked property names for sorting.

For queries that are too complex for a derived method name, write an explicit query and test it against the chosen database.

## Exercises and answers

1. What is the first page number in PageRequest.of? Answer: 0.
2. Why limit page size? Answer: to prevent expensive responses and excessive memory use.
3. What does Sort.by("title").ascending() do? Answer: orders results by title ascending.

## Challenge: build a paged endpoint

Implement GET /api/books?page=0&size=20. Answer: bind page and size as request parameters, validate page >= 0 and size between 1 and 100, create a Pageable, call the repository through a service, and return content plus totalElements and totalPages in a response DTO.
