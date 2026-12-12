# 10. Exception Handling and API Error Format

## Learning goals

An API must explain failures as carefully as successes. This chapter shows how Java exceptions flow through Spring MVC, how to map expected failures to correct HTTP statuses, how to create a stable error body, and what information must stay on the server.

## Exceptions are signals, not API responses

Suppose the service cannot find book 42. It can throw a specific exception:

~~~java
class BookNotFoundException extends RuntimeException {
    BookNotFoundException(long id) {
        super("Book " + id + " was not found");
    }
}
~~~

Throwing this exception is a Java-level decision. The web layer must translate it into an HTTP response. Do not make each controller wrap every call in a `try/catch`; that duplicates behavior and makes error bodies inconsistent.

## Handle errors centrally

~~~java
public record ApiError(String code, String message) {}

@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(BookNotFoundException.class)
    ResponseEntity<ApiError> handleMissingBook(BookNotFoundException ex) {
        ApiError error = new ApiError("BOOK_NOT_FOUND", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
}
~~~

`@RestControllerAdvice` applies to controller errors across the application. `@ExceptionHandler` chooses which exception a method handles. A client receives a stable JSON response such as `{"code":"BOOK_NOT_FOUND","message":"Book 42 was not found"}` with status 404.

## Choose status codes deliberately

- 400 Bad Request: the request is malformed or validation failed.
- 401 Unauthorized: authentication is missing, expired, or invalid.
- 403 Forbidden: the caller is authenticated but lacks permission.
- 404 Not Found: a requested resource does not exist.
- 409 Conflict: the request conflicts with current state, such as a duplicate unique ISBN.
- 500 Internal Server Error: an unexpected failure the client cannot fix by changing the request.

The exact API contract matters more than memorizing a list. A missing resource should not return 200 with an empty object. A validation error should not return 500. Choose a status that tells the client whether it can fix the input, authenticate, request permission, retry later, or contact support.

## Handle validation details

Spring raises a validation exception when `@Valid` request data fails. The handler can collect field names and safe messages into a structured response:

~~~java
public record FieldProblem(String field, String message) {}
public record ValidationError(String code, List<FieldProblem> fields) {}
~~~

In the handler, read the binding result's field errors and map them to `FieldProblem` values. Return status 400. Do not echo every rejected value: values may include passwords, tokens, or personal information. Keep field names and error codes predictable so a web client can show messages beside inputs.

## Keep internal details private

Unexpected errors should be logged with a request/correlation identifier and enough context for operators, but not returned with a stack trace, SQL statement, filesystem path, or environment variable. A safe generic response might be `{"code":"INTERNAL_ERROR","message":"The request could not be completed"}`. Log the actual exception on the server. Never log credentials or full sensitive request bodies.

Avoid catching `Exception` in every method. Catch a specific exception when you can recover locally; otherwise allow it to reach a centralized handler. A fallback handler for unexpected errors should be a last resort and should not hide failures from logs or monitoring.

## Exercises

1. Which status should represent a requested book that does not exist?
2. Which status fits a duplicate ISBN conflict?
3. Why is an error code useful in addition to a message?
4. Should an API return a Java stack trace to a client?
5. Where should a validation exception be converted into JSON?

### Answers

1. 404 Not Found.
2. 409 Conflict, assuming the API defines duplicates as a conflict.
3. Clients can make decisions using a stable identifier even if the human-readable wording changes.
4. No. It can expose internal information; log details securely and return a safe message.
5. In a centralized `@RestControllerAdvice` handler.

## Challenge: standardize a validation response

Define a response that a client can use to show two field errors, then explain how you will test it.

### Challenge answer

One design is:

~~~json
{
  "code": "VALIDATION_FAILED",
  "message": "Check the submitted fields",
  "fields": [
    {"field":"title","message":"Title is required"},
    {"field":"author","message":"Author is required"}
  ]
}
~~~

Handle the Spring validation exception in the advice, map each field error to a `FieldProblem`, and return 400. A web test should POST a blank title and author, assert status 400, assert the stable code, and assert that both field names appear. Also verify the response does not contain a stack trace or the raw rejected values.

## Key takeaways

- Exceptions communicate failures inside Java; handlers translate them into HTTP.
- Use centralized advice for consistent responses.
- Status codes should match the kind of failure.
- Give clients safe, stable codes and useful messages.
- Keep stack traces, SQL, secrets, and sensitive values out of API responses.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html); [Spring REST service guide](https://spring.io/guides/gs/rest-service)
