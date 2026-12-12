# 10. Exception Handling and API Error Format

## Return safe, consistent errors

An exception is a Java signal that an operation could not continue. Expected problems, such as a missing book, should become clear HTTP responses. Unexpected failures should be logged for developers but must not expose stack traces or secrets to clients.

~~~java
record ApiError(String code, String message) {}

@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(BookMissingException.class)
    ResponseEntity<ApiError> missing(BookMissingException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ApiError("BOOK_NOT_FOUND", ex.getMessage()));
    }
}
~~~

A controller advice applies handlers across controllers. Use 400 for invalid input, 404 for absent resources, and 500 for unexpected failures. A client benefits from a stable machine-readable code and a human-readable message. Do not return SQL or exception internals.

## Example flow

The service throws BookMissingException when a requested id does not exist. The advice catches it and returns 404 with JSON. The controller does not need to wrap every service call in a try/catch block.

## Exercises and answers

1. What status should a missing book return? Answer: 404.
2. Why use an error code as well as text? Answer: clients can branch on a stable code while message wording can improve.
3. Should a production API expose the exception stack trace? Answer: no; log internal details securely and return a safe message.

## Challenge: map invalid input

Return a standard 400 response for bean validation failures. Answer: handle MethodArgumentNotValidException in the advice, collect each field name and validation message, then return an ApiError or structured field-error list with status 400. Add a test that sends a blank title.
