# 17. Authentication, Passwords, and Spring Security

## Authentication answers who

Authentication verifies identity; authorization decides what that identity may do. Spring Security places filters around web requests, so security rules apply before controller code runs.

For learning, start with the smallest possible protected endpoint. Configure public health or sign-in routes intentionally and require authentication for private data. Security APIs evolve; follow the official reference for the Spring Security version managed by your Boot release.

~~~java
@Bean
SecurityFilterChain appSecurity(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .httpBasic(Customizer.withDefaults())
        .build();
}
~~~

HTTP Basic is convenient for local experiments, not a complete production identity system. Production applications commonly integrate an identity provider or use a carefully designed token/session flow. Always use HTTPS in transit.

Never store raw passwords. Store a salted adaptive password hash using a supported PasswordEncoder, and never log credentials or tokens. Rate-limit and monitor authentication attempts.

## Exercises and answers

1. Authentication versus authorization? Answer: authentication proves identity; authorization checks allowed actions.
2. Should a database contain raw passwords? Answer: no, only a suitable password hash.
3. Is Basic authentication safe over plain HTTP on the public internet? Answer: no; use HTTPS and a production authentication design.

## Challenge: protect an endpoint

Allow /public/info without sign-in and require authentication elsewhere. Answer: configure a SecurityFilterChain with permitAll for /public/**, authenticated for anyRequest, then test both routes anonymously. Keep management endpoints restricted too.
