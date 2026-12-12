# 06. HTTP and REST API Basics

## Learning goals

This chapter explains the request/response cycle, HTTP methods, paths, headers, bodies, status codes, and the basic REST idea of modeling data as resources. These concepts help you design endpoints before writing controller code.

## Anatomy of a request

An HTTP request has a method, a target path, headers, and sometimes a body. The method describes the requested action. The path identifies the resource. Headers carry metadata such as the content format or authentication information. The body carries data for operations such as creating or updating a record.

~~~http
POST /api/books HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"title":"Dune","author":"Frank Herbert"}
~~~

The client is asking the server to create a book in the books collection. The Content-Type header says the body is JSON. The server decodes this JSON into Java request data, validates it, performs the use case, and responds.

## Model resources with URLs

A resource is a thing the API exposes, such as a book. A collection URL usually names many resources, while an item URL includes an identifier:

~~~text
/api/books       the collection
/api/books/42    one book
/api/authors/8   one author
~~~

Choose nouns in URLs and let HTTP methods express the action. Avoid action-shaped paths such as `/getBook?id=42` when the resource can be represented as `/api/books/42`.

## Use methods consistently

- `GET /api/books` reads the collection; `GET /api/books/42` reads one item. GET should not change server state.
- `POST /api/books` commonly creates a new item. The server often chooses its ID.
- `PUT /api/books/42` replaces a resource representation. Repeating the same PUT should leave the resource in the same state (idempotence).
- `PATCH /api/books/42` changes selected fields. Define clearly how omitted fields behave.
- `DELETE /api/books/42` removes an item. Repeating a delete should not create a second effect.

Idempotence means repeating the same request has the same intended final effect. It matters when networks time out and clients cannot tell whether the server completed an operation.

## Read status codes as part of the API

A status code tells the client the broad outcome. Return 200 for a successful read with a body, 201 when creation succeeds, and 204 when an operation succeeds with no response body. Return 400 for invalid input, 401 when authentication is absent or invalid, 403 when the authenticated caller lacks permission, and 404 when a resource is not found. Use 500 for unexpected server failures, while logging useful details privately.

The status and the body should agree. Do not send 200 with an error message in JSON; clients, caches, monitoring, and API tools depend on correct status codes.

## Query parameters and headers

Query parameters refine a request:

~~~text
GET /api/books?page=0&size=10&sort=title
GET /api/books?author=Le%20Guin
~~~

Headers describe the request or response. Common examples are `Content-Type: application/json` and `Accept: application/json`. A request body is not generally used with GET; use query parameters for filters and pagination.

## Try requests with curl

Read one book:

~~~sh
curl -i http://localhost:8080/api/books/42
~~~

Create a book:

~~~sh
curl -i -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Dune","author":"Frank Herbert"}'
~~~

The `-i` flag displays status and headers. On Windows PowerShell, `curl` may be an alias in some versions; `curl.exe` avoids ambiguity, or use an API client.

## Exercises

1. Design the method and path for listing books, reading book 42, creating a book, and deleting book 42.
2. What is the difference between 401 and 403?
3. Why should GET not delete a record?
4. What does an Accept header tell the server?
5. What does idempotent mean for repeated HTTP requests?

### Answers

1. `GET /api/books`, `GET /api/books/42`, `POST /api/books`, and `DELETE /api/books/42`.
2. 401 indicates missing or invalid authentication; 403 means the caller is authenticated but lacks permission.
3. Clients and caches assume GET reads data. Changing state on GET can cause accidental changes when a browser or proxy repeats the request.
4. It describes response formats the client can handle, such as JSON.
5. Repeating the request has the same intended effect on server state as sending it once.

## Challenge: design a predictable create API

Design a request and success response for creating a book. Include the method, path, body, status, and useful header. Then decide what to return when title is missing.

### Challenge answer

Request: `POST /api/books` with JSON body `{"title":"Dune"}` and `Content-Type: application/json`. On success return `201 Created`, a `Location: /api/books/42` header, and optionally the created BookView body. If title is missing, return `400 Bad Request` with a safe validation response that identifies the title field. The client should not choose the database ID.

## Key takeaways

- An HTTP request carries a method, path, headers, and sometimes a body.
- Resource URLs are nouns; HTTP methods communicate the operation.
- Status codes are part of the contract, not decoration.
- Use query parameters for filters and pagination, and headers for metadata.
- Test APIs with real requests so you can inspect status, headers, and JSON.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html); [Spring REST service guide](https://spring.io/guides/gs/rest-service)
