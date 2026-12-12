# 20. API Documentation and Versioning

## Help API users understand the contract

API documentation describes paths, methods, parameters, request bodies, response shapes, authentication, and errors. Keep it close to the code so it changes with the application. OpenAPI is a common machine-readable format; a compatible documentation library can generate a web page from controller annotations.

Document examples and status codes, not only the happy path. A consumer should know what a missing ID and invalid body look like. Check the documentation library version against the Boot version in your project.

Version only when clients need a deliberate compatibility boundary. Possible approaches include a path such as /api/v1/books or a media/header strategy. Do not create a new version for every small internal change. Prefer additive changes, such as an optional response field, when existing clients can ignore it.

## Example contract

~~~text
POST /api/v1/books
Request: { "title": "Dune" }
Success: 201 Created, Location: /api/v1/books/42
Invalid: 400 Bad Request with field errors
~~~

The contract clarifies what a client can expect before it calls the endpoint.

## Exercises and answers

1. What should API docs include? Answer: method, path, inputs, output, statuses, auth, and examples.
2. Is renaming a response field usually backward compatible? Answer: no, existing clients may depend on the old field.
3. When should a breaking change get a version boundary? Answer: when clients need time to migrate without unexpected breakage.

## Challenge: document an endpoint

Write a contract for deleting a book. Answer: DELETE /api/v1/books/{id}; success may be 204 No Content, missing ID returns 404, and the operation requires an authorized user. Include whether repeated delete requests are treated as 404 or idempotent success.
