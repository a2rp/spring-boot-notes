# 09. Input Validation and User-Friendly Errors

## Validate at the boundary

Clients can send missing, blank, too-long, or malformed values. Validate input on the server even if a web form already checks it.

~~~java
public record CreateBookRequest(
    @NotBlank(message = "Title is required")
    @Size(max = 120, message = "Title must be at most 120 characters")
    String title,

    @Email(message = "Enter a valid email")
    String contactEmail
) {}
~~~

Trigger validation by adding @Valid before @RequestBody in the controller method. Include the validation dependency selected by Spring Initializr. Invalid input should normally return 400 Bad Request with field names and helpful messages, not a Java stack trace.

Validation annotations check local facts such as length and format. Rules requiring the database, such as whether an ISBN already exists, belong in a service and may use a repository.

## Exercises and answers

1. What does @NotBlank reject? Answer: null, empty, and whitespace-only strings.
2. Why is client-side validation insufficient? Answer: clients can bypass the UI and call the HTTP endpoint directly.
3. Where should duplicate ISBN validation happen? Answer: in the service, backed by a database uniqueness constraint.

## Challenge: validate quantity

Accept a quantity from 1 to 100. Answer: use @Min(1) and @Max(100) on an integer DTO component and add @Valid to the controller request parameter. Test 0, 1, 100, and 101; only 1 and 100 are boundary-valid.
