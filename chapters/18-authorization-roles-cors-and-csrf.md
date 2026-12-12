# 18. Authorization, Roles, CORS, and CSRF

## Decide who may do what

Authorization is a permission check after identity is known. A common rule lets any authenticated user read a book but only an editor create or delete books. Express policy in security configuration and, for sensitive use cases, enforce it at the service boundary as well.

~~~java
.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.GET, "/api/books/**").hasAnyRole("READER", "EDITOR")
    .requestMatchers("/api/books/**").hasRole("EDITOR")
    .anyRequest().authenticated())
~~~

Role helpers usually expect a role name without the ROLE_ prefix. Verify this behavior for your Spring Security version.

CORS controls which browser origins may read responses from an API. It is not authentication and does not stop command-line clients. Allow only the web origins and methods the application needs; avoid wildcard origins with credentials.

CSRF protection helps prevent a browser from sending unwanted authenticated state-changing requests. Whether it applies depends on how credentials are carried. Do not disable it without understanding the application's session and token model.

## Exercises and answers

1. Does CORS replace authentication? Answer: no.
2. What does a 403 mean? Answer: the identity is understood but does not have permission.
3. Should every origin be allowed in production? Answer: no, configure the trusted front-end origins.

## Challenge: role-protect writes

Let readers GET books and editors POST books. Answer: define method-specific request matchers with GET mapped to the reader/editor role set and POST mapped to editor only. Write tests for anonymous, reader, and editor cases, including the expected status for each.
