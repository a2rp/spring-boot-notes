# 20. API Documentation and Versioning

## Learning goals

An API is a contract between the server and its clients. This chapter shows what to document, how an OpenAPI description helps humans and tools, how to make compatible changes, and when a breaking change needs a version boundary.

## Document the whole contract

For each endpoint, explain its HTTP method and path, path/query/header parameters, request body, response body, status codes, authentication requirements, and common errors. Include examples for valid and invalid requests. A path name alone is not enough: clients need to know whether a missing field is allowed and whether a successful delete returns a body.

~~~text
POST /api/v1/books
Request: { "title": "Dune", "author": "Frank Herbert" }
Success: 201 Created, Location: /api/v1/books/42, response body: BookResponse
Invalid title: 400 Bad Request, code: VALIDATION_FAILED
Duplicate ISBN: 409 Conflict, code: ISBN_ALREADY_EXISTS
Authentication: editor role required
~~~

OpenAPI is a machine-readable description of an HTTP API. Tooling can generate reference pages, clients, and contract checks from it. A Spring documentation library can generate an OpenAPI document from controller mappings and annotations. Choose a library release compatible with your Spring Boot version; library compatibility changes over time. Review the generated document rather than assuming it describes your intended contract correctly.

## Make compatible changes when possible

An additive optional response field is often backward compatible because clients can ignore fields they do not use. Removing a field, changing its meaning, changing a type, renaming a path, or making an optional request field mandatory may break clients. Even changing an error status can affect client behavior.

Before changing a public API, ask:

1. Which clients use this endpoint?
2. Can the change be added without removing the old behavior?
3. How will clients migrate?
4. How long will both contracts be supported?
5. How will usage and deprecation be communicated?

Versioning can use a path such as `/api/v1/books`, a media type, or a header. A path version is easy to see and route, but it creates parallel endpoint families. Pick a documented strategy and use it consistently. Do not create a new version for every internal refactor.

## Deprecate deliberately

When replacing a field or endpoint, announce the replacement, document the timeline, and measure whether old clients still use it. Keep compatibility for the announced period if possible. Remove old behavior only after consumers have had a reasonable migration path. For internal APIs, coordinate the deployment order so producers and consumers do not become incompatible.

## Exercises

1. Name five things a client needs to know about an endpoint.
2. Is adding an optional response field usually safer than removing one?
3. Why should generated OpenAPI output be reviewed?
4. Should an API get a new major version for every internal code change?
5. What should happen before a public field is removed?

### Answers

1. Method, path, parameters, body shape, success/error statuses, response shape, authentication, or examples (any five).
2. Yes, because clients can usually ignore a new field, while they may rely on an existing field.
3. Generation may omit intended semantics or use defaults that do not match the actual contract.
4. No. Version boundaries are for deliberate compatibility changes, not internal refactoring.
5. Communicate deprecation, provide a replacement, give consumers time, and monitor old usage.

## Challenge: document a delete endpoint

Write a contract for deleting book 42. Include success, missing resource, authentication, and retry behavior.

### Challenge answer

`DELETE /api/v1/books/42` requires an authenticated editor. Success returns 204 No Content. A missing book returns 404 with `BOOK_NOT_FOUND`, if that is the chosen contract. Repeating the delete should have documented behavior: either 404 because the resource is now absent, or idempotent 204 success. Clients should not assume one behavior until it is specified. Include an OpenAPI example and a test that checks status and permission rules.

## Key takeaways

- Document request, response, status, auth, and error behavior with examples.
- OpenAPI helps tools and people, but review its generated contract.
- Prefer additive changes when existing clients must keep working.
- Version and deprecate public changes deliberately, with a migration plan.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html); [Spring REST service guide](https://spring.io/guides/gs/rest-service)
