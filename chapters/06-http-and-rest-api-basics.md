# 06. HTTP and REST API Basics

## A request and a response

An HTTP request has a method, path, headers, and optionally a body. The response has a status code, headers, and optionally a body. REST-style APIs model things as resources and use HTTP methods to act on them.

~~~text
GET    /api/books       read books
GET    /api/books/12    read one book
POST   /api/books       create a book
PUT    /api/books/12    replace book 12
PATCH  /api/books/12    partially update book 12
DELETE /api/books/12    remove book 12
~~~

Common success statuses include 200 OK, 201 Created, and 204 No Content. Common failures include 400 Bad Request, 401 Unauthorized (not signed in), 403 Forbidden (signed in but not allowed), and 404 Not Found.

Headers describe the request or response. Content-Type: application/json says that a body is JSON. A query parameter refines a request, for example GET /api/books?page=0&size=10.

## Example request

~~~sh
curl -i http://localhost:8080/api/books/12
~~~

The -i option displays status and headers. An API should use consistent statuses and predictable JSON so clients can respond correctly.

## Exercises and answers

1. Which method creates a resource? Answer: usually POST.
2. What is the difference between 401 and 403? Answer: 401 means authentication is missing or invalid; 403 means the identity lacks permission.
3. What does Content-Type describe? Answer: the format of the request or response body.

## Challenge: design a books API

Choose paths and methods for list, detail, create, and delete. Answer: GET /api/books, GET /api/books/{id}, POST /api/books, and DELETE /api/books/{id}. Return 201 with a Location header when creation succeeds.
