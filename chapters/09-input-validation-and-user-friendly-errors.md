# 09. Input Validation and User-Friendly Errors

## Learning goals

Validation checks that incoming values meet rules before the application performs a use case. This chapter covers bean-validation annotations, triggering validation in a controller, designing useful error messages, and deciding which rules belong in a service or database.

## Validate at the HTTP boundary

The browser is not a trusted boundary. A mobile app, script, or attacker can call the API without using your form, so server-side validation is required even when the UI also checks values.

~~~java
public record CreateBookRequest(
    @NotBlank(message = "Title is required")
    @Size(max = 120, message = "Title must be at most 120 characters")
    String title,

    @NotBlank(message = "Author is required")
    @Size(max = 100, message = "Author must be at most 100 characters")
    String author,

    @Email(message = "Enter a valid email address")
    String contactEmail
) {}
~~~

Add the validation starter selected by Spring Initializr for your Boot version. `@NotBlank` rejects null, empty, and whitespace-only text. `@Size` limits string length. `@Email` checks a basic email-like format; it cannot prove that the address exists.

## Trigger validation

Use `@Valid` on the controller's request parameter:

~~~java
@PostMapping
ResponseEntity<BookResponse> create(
        @Valid @RequestBody CreateBookRequest request) {
    BookResponse saved = service.create(request);
    URI location = URI.create("/api/books/" + saved.id());
    return ResponseEntity.created(location).body(saved);
}
~~~

When input is invalid, Spring stops before the method body and raises a validation exception. Centralized exception handling can return 400 with a list of field errors; Chapter 10 builds that response. This keeps the controller from repeating manual checks in every endpoint.

## Validate different kinds of values

Use constraints suited to the field:

~~~java
public record CreateOrderRequest(
    @NotNull @Min(1) @Max(100) Integer quantity,
    @NotNull @DecimalMin("0.01") BigDecimal unitPrice,
    @Pattern(regexp = "^[A-Z]{2}-[0-9]{6}$") String reference
) {}
~~~

Use wrapper types such as `Integer` when null is different from zero. A primitive `int` cannot be null. Validate nested DTOs with `@Valid` on the nested component and validate each child field. Do not overcomplicate validation with regular expressions when a clearer standard constraint exists.

## Separate shape rules from business rules

Some rules can be checked using only one request: title is required, quantity is positive, or a field has a maximum length. Bean Validation is a good fit. Other rules depend on current application data: the ISBN must be unique, a user may borrow only five books, or an account must have enough balance. Put those checks in the service and protect important invariants with database constraints where possible.

Why both service and database? Two requests can arrive at the same time. Both may query “is this ISBN unused?” and both get yes. A unique database constraint prevents the duplicate even under that race. The service can catch the conflict and translate it into a friendly response.

## Design errors for humans and programs

A useful validation response can include a stable error code, a short summary, and field-specific details, for example:

~~~json
{
  "code": "VALIDATION_FAILED",
  "message": "Check the submitted fields",
  "fieldErrors": [
    {"field":"title","message":"Title is required"}
  ]
}
~~~

Do not include stack traces, rejected passwords, or sensitive input in the response. Avoid returning implementation names such as Java exception classes as the public contract.

## Exercises

1. What does `@NotBlank` reject that `@NotNull` alone does not?
2. Where does `@Valid` go for a JSON request body?
3. Which rule belongs in the service: “title is at most 120 characters” or “this ISBN is not already stored”?
4. Why can a database uniqueness constraint still be needed if the service checks for duplicates?
5. Why is it useful to return a field name with a validation message?

### Answers

1. `@NotBlank` also rejects empty text and text containing only whitespace; `@NotNull` rejects only null.
2. On the controller parameter beside `@RequestBody`.
3. Maximum title length is a request-shape rule; ISBN uniqueness depends on stored data and belongs in the service, with a database constraint for race safety.
4. Concurrent requests can pass the service check at the same time. The database constraint is the final protection.
5. A client can show the message beside the field that needs correction.

## Challenge: validate a paginated request

Accept a page number from 0 upward and a page size from 1 to 100. Return 400 for invalid values. Include a test plan.

### Challenge answer

~~~java
public record PageRequestDto(
    @Min(0) int page,
    @Min(1) @Max(100) int size
) {}
~~~

Put `@Valid` on the controller request model or validate query parameters using the validation approach supported by your Spring version. Test page -1, size 0, size 1, size 100, and size 101. The invalid cases should return 400; the boundary-valid cases should proceed. Use an integration or controller-slice test to verify the HTTP status, not only the annotation declaration.

## Key takeaways

- Validate all client input on the server.
- Bean Validation is useful for local shape and range rules.
- Service and database checks protect rules that depend on stored data.
- Return safe, field-specific messages with a stable error format.
- Test both invalid examples and exact boundary values.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
