# 18. Authorization, Roles, CORS, and CSRF

## Learning goals

This chapter moves from knowing who the caller is to deciding what they may do. It also distinguishes authorization from CORS and CSRF, three terms beginners often mix up.

## Authorization applies permissions

Imagine a reading-list API with two roles: READER can view books, while EDITOR can create or delete them. A route policy can express that rule:

~~~java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers(HttpMethod.GET, "/api/books/**")
        .hasAnyRole("READER", "EDITOR")
    .requestMatchers(HttpMethod.POST, "/api/books/**")
        .hasRole("EDITOR")
    .requestMatchers(HttpMethod.DELETE, "/api/books/**")
        .hasRole("EDITOR")
    .anyRequest().authenticated());
~~~

Spring's role helpers commonly add the `ROLE_` prefix when checking a role, so the stored authority may be `ROLE_EDITOR` even though configuration says `EDITOR`. Confirm the convention in the version you use. A request that is authenticated but fails a permission rule normally gets 403 Forbidden.

Some rules concern a particular object's owner, not only a broad role. For example, a reader may edit their own review but not another person's. Check ownership in the service after loading the resource; never trust a user ID supplied by the request as proof of ownership. Method security can also express service-level rules, but enable and test it deliberately.

## CORS controls browser cross-origin access

Browsers enforce same-origin restrictions. If a front end at `https://app.example` calls an API at `https://api.example`, the API may need Cross-Origin Resource Sharing configuration. CORS tells browsers which origins, methods, and headers may access responses. It does not authenticate the caller and does not stop curl, mobile apps, or server-to-server clients.

Allow only the specific trusted origins and methods needed. Avoid `*` for origins when credentials are allowed. CORS is not a replacement for authorization or HTTPS.

## CSRF protects cookie-based browser sessions

Cross-Site Request Forgery occurs when a browser automatically attaches credentials, such as a session cookie, to a request initiated by an untrusted site. CSRF defenses require a browser to provide a token or use another deliberate mitigation. Spring Security commonly enables CSRF protection for session-based browser applications.

Do not disable CSRF merely because an application is “an API.” Whether it applies depends on how credentials are sent and whether a browser automatically attaches them. A stateless API using bearer tokens in an Authorization header has a different threat model from a cookie-authenticated web app, but the full design must still account for browsers, token storage, and CORS. Follow the official guidance for the selected Security version.

## Test the policy matrix

Write tests for each identity and action, not only for the happy path:

| Caller | GET books | POST book | DELETE book |
|---|---:|---:|---:|
| Anonymous | 401 | 401 | 401 |
| Reader | 200 | 403 | 403 |
| Editor | 200 | 201 | 204 |

The exact status for anonymous access depends on the configured entry point, but should be deliberate and consistent. Also test a user who has a role but does not own the resource.

## Exercises

1. What is the difference between authentication and authorization?
2. Does CORS stop a command-line client from calling your API?
3. Why is a wildcard CORS origin risky with credentials?
4. When is CSRF especially important?
5. Why should an API not trust a supplied owner ID?

### Answers

1. Authentication proves identity; authorization decides whether that identity can perform an action.
2. No. CORS is enforced by browsers, not a general API firewall.
3. It can allow untrusted sites to use credentialed browser access and violates the intended trust boundary.
4. When browsers automatically attach credentials such as session cookies to state-changing requests.
5. A caller could claim another user's ID; derive identity from the authenticated principal and verify ownership on the server.

## Challenge: implement and test editor-only writes

Readers and editors can view books, but only editors can create or delete them. A user can edit only their own review. Write the access rules and test cases.

### Challenge answer

Use method-specific request matchers: GET requires READER or EDITOR; POST and DELETE require EDITOR. For review updates, load the review and compare its stored owner with the authenticated principal in the service; reject mismatches with an access-denied result. Test anonymous, reader, editor, own-review, and another-user's-review cases. Separately configure CORS to allow only the known front-end origin. Keep CSRF enabled for cookie-based browser sessions unless the architecture and reviewed security policy justify another arrangement.

## Key takeaways

- Authorization is a server-side permission decision; roles are one way to express it.
- Object ownership must be checked against the authenticated identity.
- CORS is a browser policy, not authentication.
- CSRF defenses matter when browsers automatically attach credentials.
- Test the full identity/action matrix and use least privilege.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Security reference](https://docs.spring.io/spring-security/reference/); [Spring Boot security](https://docs.spring.io/spring-boot/reference/web/spring-security.html)
