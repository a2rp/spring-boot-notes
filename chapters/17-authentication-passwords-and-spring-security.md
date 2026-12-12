# 17. Authentication, Passwords, and Spring Security

## Learning goals

Authentication answers “who is making this request?” Spring Security places a filter chain in front of web controllers so requests can be checked before application code runs. This chapter introduces the filter chain, public and protected routes, password hashing, and why a small local example is not a full production identity system.

## Add security intentionally

Use Spring Initializr to add the Spring Security dependency that matches your Boot release. With the starter present, the application is secured by default. This may surprise you: a previously open endpoint can start asking for credentials. That is a useful fail-safe. Decide deliberately which routes are public and which need an authenticated identity.

## Configure a simple route policy

~~~java
@Configuration
class SecurityConfiguration {
    @Bean
    SecurityFilterChain appSecurity(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .build();
    }
}
~~~

This example allows routes under `/api/public/` and requires authentication for the rest. HTTP Basic is included only as a teaching example because it makes the identity exchange easy to observe with an API client. It must be sent over HTTPS outside a local experiment. Browser-based sessions, OAuth2/OIDC login, and bearer-token APIs have different configuration needs. Follow the official Spring Security reference for the version managed by your Boot release; security APIs and defaults evolve.

The snippet demonstrates authorization rules and a mechanism for supplying credentials. It does not yet define production users, roles, password recovery, account lockout, audit, or CSRF policy. Do not copy a teaching snippet into production without designing those pieces.

## Never store raw passwords

Passwords must not be stored as readable text. A password encoder transforms a password into a salted, adaptive hash that can be checked later without recovering the original password. Use Spring Security's supported `PasswordEncoder` implementation and let its defaults be selected according to current guidance. Do not create your own hash algorithm, and do not use a fast general-purpose hash such as plain SHA-256 for password storage.

~~~java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
~~~

The exact encoder and work factor should follow current recommendations and operational capacity. For a real service, store only the resulting encoded value. Never log the password, send it back in an API response, or commit sample production credentials.

## Authentication versus authorization

Authentication proves identity. Authorization checks what the identity may do. A signed-in reader might view books but not create or delete them. Roles and authorities are covered in Chapter 18. A route rule should follow least privilege: grant only the actions needed for the user or service.

## Common concepts

- **Security filter chain:** filters requests before controllers; can authenticate, reject, or continue the request.
- **Principal:** the identity associated with an authenticated request.
- **Credential:** proof used to establish identity; protect it as a secret.
- **Session:** server-side state that can remember a browser login.
- **Bearer token:** a credential presented by a client, often used for APIs; validate signature, issuer, audience, expiration, and intended use according to the chosen protocol.

Do not implement token parsing by splitting strings or trusting a decoded payload. Use a mature security library and verify claims cryptographically.

## Exercises

1. What is authentication, and how is it different from authorization?
2. Why does adding the security starter change an open application?
3. Should the database store a user's original password?
4. Is the HTTP Basic example appropriate over public plain HTTP?
5. What should an application do if a password is accidentally logged?

### Answers

1. Authentication establishes identity; authorization checks permissions for an action.
2. Spring Security applies a secure default filter chain rather than silently leaving every route public.
3. No. Store a salted adaptive password hash using a supported encoder.
4. No. Credentials are not protected on plain HTTP; use HTTPS and a production authentication design.
5. Treat the credential as exposed, remove access to the log where possible, rotate/reset it, and fix the logging path.

## Challenge: protect a private profile endpoint

Allow `GET /api/public/info` anonymously and require authentication for `GET /api/profile`. Write a test plan and identify what must not be included in logs.

### Challenge answer

Configure a `SecurityFilterChain` with `requestMatchers("/api/public/**").permitAll()` followed by `anyRequest().authenticated()`. Test the public route anonymously and expect success. Test `/api/profile` anonymously and expect the authentication response (commonly 401 for an API). Authenticate a test user and expect the profile response. Never log the password, Authorization header, bearer token, or sensitive profile body. Add role checks in Chapter 18 if only particular users should access the profile.

## Key takeaways

- Spring Security checks requests before controllers.
- Authentication identifies callers; authorization evaluates access.
- Use a supported adaptive password hash; never store or log raw passwords.
- A local Basic-auth demo is not a complete production identity solution.
- Review version-specific security defaults and use HTTPS for credentials.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Security reference](https://docs.spring.io/spring-security/reference/); [Spring Boot security](https://docs.spring.io/spring-boot/reference/web/spring-security.html)
