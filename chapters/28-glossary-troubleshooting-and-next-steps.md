# Chapter 28: Glossary, Troubleshooting, and Next Steps

This final chapter is a reference you can return to while building the reading-list API or your own Spring Boot project. It collects common terms, gives a calm method for investigating errors, and suggests a practical path after finishing the course.

## 1. A troubleshooting mindset

An error is evidence about what the program tried to do. Read it before changing code. A useful investigation is small and repeatable:

1. **Reproduce the problem.** Write down the exact command, URL, request body, profile, and action that caused it.
2. **Read the first useful error.** In a Java stack trace, the final `Caused by:` section often gives the underlying exception. The first application line above it often shows where your code entered the failing library.
3. **Classify the failure.** Is it a compile problem, application startup problem, HTTP response problem, database problem, test problem, or deployment problem?
4. **Check the nearest inputs.** Look at the spelling of a property, route, JSON field, environment variable, database URL, and active profile.
5. **Change one thing.** Make one small correction, run the same check again, and note what changed.
6. **Add a regression check.** When practical, add a test that would catch the same mistake next time.

Avoid changing several unrelated settings at once. If the behavior improves, you will not know which change fixed it; if it gets worse, it is harder to return to a known state.

### Example: diagnose a failed request

Suppose `GET http://localhost:8080/api/books/42` returns `404`.

- First check whether the application is running and whether its startup log says it started on port `8080`.
- Check the exact route mapping, including `/api`, pluralization, and the path variable name.
- Try a known existing ID. If that works, the route exists and book `42` may simply be missing.
- Decide what the API contract says for a missing book. A `404` may be the correct result, not a defect.
- Add or update a controller/service test for both an existing ID and an unknown ID.

This prevents a common mistake: treating every non-`2xx` response as an application bug. A well-designed API intentionally returns client errors when a request is invalid or a resource does not exist.

## 2. Glossary

### Java and Spring terms

| Term | Beginner-friendly meaning |
|---|---|
| **JDK** | The Java Development Kit. It includes tools such as the compiler and runtime needed to build and run Java programs. |
| **JVM** | The Java Virtual Machine. It runs compiled Java bytecode. |
| **Bytecode** | The `.class` instructions produced by the Java compiler and executed by a JVM. |
| **Maven** | A build tool that downloads dependencies and runs tasks such as compile, test, and package. |
| **Dependency** | A library or module your project uses, such as Spring Web or a database driver. |
| **Spring container** | The part of Spring that creates and manages application objects called beans. |
| **Bean** | An object whose creation and lifecycle are managed by the Spring container. |
| **Dependency injection (DI)** | Supplying an object with the collaborators it needs, instead of having it create them itself. |
| **Inversion of control (IoC)** | A design where the framework controls object creation and calls your application code at the right time. DI is a common way Spring provides IoC. |
| **Application context** | Spring's container that holds beans and application configuration. |
| **Auto-configuration** | Spring Boot's conditional setup of common components based on the classpath and configuration. It can be customized or overridden. |
| **Starter** | A dependency bundle that brings together commonly needed libraries for a feature area. |
| **Profile** | A named configuration set, often used to separate local, test, and production behavior. |
| **Configuration properties** | Values supplied outside application logic, such as a port, database URL, or upload limit. |

### Web and API terms

| Term | Beginner-friendly meaning |
|---|---|
| **Client** | A program that sends a request to an API, such as a browser, mobile app, or command-line tool. |
| **Server** | A program that receives requests and sends responses. A Spring Boot web application commonly acts as one. |
| **HTTP** | The request-and-response protocol commonly used by web browsers and REST APIs. |
| **Endpoint** | A URL path and HTTP method that represent an API operation, such as `GET /api/books`. |
| **Route mapping** | The rule that connects a method and path to controller code. |
| **Status code** | A number in an HTTP response describing the outcome, such as `200`, `201`, `400`, `404`, or `500`. |
| **JSON** | A text format for structured data, using objects, arrays, strings, numbers, booleans, and `null`. |
| **DTO** | Data Transfer Object: a type designed for data entering or leaving an application boundary. |
| **Serialization** | Converting an in-memory object into a transport format such as JSON. |
| **Deserialization** | Converting a transport value such as JSON into an in-memory object. |
| **Validation** | Checking that supplied data follows rules, such as a required title or a maximum length. |
| **CORS** | A browser security mechanism that controls whether a web page from one origin may call another origin. It is not user authentication. |
| **CSRF** | Cross-Site Request Forgery: a risk where a browser can be tricked into sending an unwanted authenticated request. Protections depend on how credentials are stored and used. |
| **Authentication** | Establishing who a user or client is. |
| **Authorization** | Deciding what an authenticated user or client is allowed to do. |

### Database, testing, and operations terms

| Term | Beginner-friendly meaning |
|---|---|
| **Relational database** | A database that organizes data in tables with rows, columns, and relationships. |
| **Primary key** | A value that uniquely identifies a row in a table. |
| **Foreign key** | A constraint that links a value in one table to a row in another table. |
| **ORM** | Object-Relational Mapping: a technique for working with relational rows through application objects. |
| **JPA** | A Java specification for object-relational persistence. Hibernate is a common JPA implementation. |
| **Entity** | A Java object mapped to persisted database data by an ORM. |
| **Repository** | A component responsible for reading and writing persisted data. Spring Data can generate common repository operations. |
| **Transaction** | A group of database operations treated as one unit. A transaction can commit its work or roll it back after failure. |
| **Migration** | A versioned database schema change that can be applied consistently across environments. |
| **Unit test** | A focused test of a small piece of behavior, often without starting the full application. |
| **Integration test** | A test that checks how multiple parts work together, such as an HTTP endpoint and database. |
| **Mock** | A test replacement that imitates a collaborator and can be configured to return values or verify calls. |
| **Log** | A recorded event or diagnostic message produced while an application runs. |
| **Actuator** | Spring Boot's module for operational endpoints such as health and metrics, which must be exposed thoughtfully. |
| **Health check** | A signal about whether an application or dependency is available enough to serve its intended work. |
| **JAR** | A packaged Java archive that can contain compiled classes and resources. Spring Boot can build executable JARs. |
| **Container image** | A packaged filesystem and metadata used by a container runtime to run an application in a repeatable environment. |
| **Environment variable** | A value supplied to a process by its environment, commonly used for deployment configuration and secrets. |

## 3. Common problems and a practical first check

### The application does not compile

Read the compiler's first error, not only the final Maven summary. Check the named file and line. Typical causes include a missing import, mismatched braces, a class placed in the wrong package, a method called with the wrong type, or a dependency missing from `pom.xml`.

Run the smallest useful command from the project root:

```bash
./mvnw -q -DskipTests compile
```

On Windows PowerShell, use `./mvnw.cmd -q -DskipTests compile` if the wrapper script is named `mvnw.cmd`. Do not skip tests for normal verification; this command is only a fast way to isolate compilation.

### The application fails during startup

Look for the first `APPLICATION FAILED TO START` message and its cause. Then check:

- Is the required environment variable present and spelled exactly as the configuration expects?
- Is the selected profile the one you intended?
- Is the port already used by another process?
- Is the database running and reachable at the configured host and port?
- Does the error say that a bean is missing or that multiple beans match? If so, inspect component scanning, annotations, constructors, and conditional configuration.

For a port conflict, either stop the process already listening on that port or select a different local port. Do not change production settings merely to make a local process start.

### You get `404 Not Found`

Check the HTTP method and full path, including any class-level prefix such as `/api`. Confirm that the controller is discovered by Spring and that a route is actually mapped. If the route takes an ID, distinguish “route not found” from “route matched but resource does not exist”; your API may map those to different error messages even when both use a `404` status.

### You get `400 Bad Request`

The request may contain malformed JSON, a missing required field, a wrong field type, or a validation failure. Compare the request with the DTO and validation rules. For example, a number cannot be supplied as an arbitrary word if the DTO expects an integer. Return a helpful field-level message without exposing implementation details.

### You get `401` or `403`

- `401 Unauthorized` generally means authentication is missing or invalid.
- `403 Forbidden` generally means the caller was authenticated but is not permitted to perform the action, although security configurations can vary.

Check the security filter chain, route rules, token or session details, and the identity's authorities. Do not “fix” this by allowing every request unless the endpoint is intentionally public.

### The database connection fails

Check the database process, hostname, port, database name, credentials source, JDBC URL, active profile, and driver dependency. A service name that works inside a container network may not work from the host machine. A successful application startup does not always prove that every query or migration will succeed, so verify the operation you need.

### Data does not appear after saving

Check that the service calls the repository save operation and that the transaction commits. Verify the active database and schema: local and test profiles may point to different databases. Check whether an exception caused a rollback and whether you are querying the same database the application writes to. Avoid assuming that an ORM method call means the transaction has already committed.

### A test passes alone but fails in the suite

Look for shared mutable state, fixed ports, test-order assumptions, leftover database records, time-based assumptions, or tests that use a different profile. Tests should create the data they need and clean up or isolate state. Prefer deterministic clocks and generated unique values where appropriate.

### A container starts and then exits

Read its logs before changing its configuration. Check the container's command, exposed port, required environment variables, database hostname, image architecture, and whether the application process is still running. The application usually listens on a port inside the container; a host port mapping connects to it but does not change the application's listening port.

## 4. Useful commands for a repeatable check

Run commands from the repository root. The Maven Wrapper keeps the Maven version controlled by the project wrapper files.

```bash
# Compile application sources
./mvnw compile

# Run the complete test suite
./mvnw test

# Package the application
./mvnw package

# Run the packaged executable JAR (replace the name with the built file)
java -jar target/reading-list-api.jar
```

On Windows, use the repository's `mvnw.cmd` wrapper in PowerShell. Exact target JAR names depend on the project artifact and version. Inspect the `target` directory after packaging instead of assuming a fixed filename.

To inspect an endpoint with a command-line HTTP client:

```bash
curl -i http://localhost:8080/api/books
```

For JSON input, send an appropriate `Content-Type: application/json` header and a valid body. If a request fails, record the request and response status so it can be reproduced.

## 5. Exercises with answers

Try to answer before reading each solution.

### Exercise 1: classify an error

The application compiles, starts, and `GET /api/books` works. `POST /api/books` returns `400` when the JSON body omits `title`. Is this more likely a route-mapping problem or an input-validation result?

**Answer:** It is likely an input-validation result. The route was reached and the server understood enough of the request to reject its missing required data. Inspect the response body and validation rules to confirm.

### Exercise 2: distinguish `401` from `403`

A request has no valid login credentials and receives `401`. After logging in as a read-only user, the same user tries to delete a book and receives `403`. What changed?

**Answer:** The first caller was not authenticated. In the second request the caller was identified, but the user's permissions did not allow deletion. Check authentication and authorization separately.

### Exercise 3: find the right database

An insert succeeds, but a database client shows no row. Name three checks to perform before changing the entity mapping.

**Answer:** Confirm the active Spring profile; inspect the resolved JDBC URL/database/schema; and verify that the database client is connected to the same host and database. Also check whether the transaction committed and whether the query filters out the row.

### Exercise 4: read a stack trace

You see a long stack trace with a final cause saying `Connection refused` for the configured database address. What should you inspect first?

**Answer:** Check that the database service is running and reachable at that exact host and port from the application's runtime environment. Then check container networking and the selected profile. Renaming a Java method is unlikely to fix a refused network connection.

### Exercise 5: make a flaky test reproducible

A test fails only when run after another test. Give two likely causes and one improvement.

**Answer:** The tests may share database records or mutable static state, or depend on test order. Make each test create its own data, isolate/clean shared state, and remove order assumptions. Rerun the failing test alone and as part of the full suite to verify the fix.

## 6. Final challenge: write a useful incident note

Suppose a deployed API returns `500` for `POST /api/books` when the database is temporarily unavailable. Write a short investigation note with the symptom, evidence, likely cause, safe immediate action, and regression prevention.

### Example answer

> **Symptom:** Creating a book sometimes returns `500` during a database interruption. **Evidence:** Application logs show a database connection exception at the repository call; the same request succeeds when the database is available. **Likely cause:** The API currently exposes an unexpected infrastructure failure as a generic server error. **Immediate action:** Confirm database health, preserve the correlation/request ID, and avoid retrying writes blindly because the outcome could be uncertain. Keep the response generic so it reveals no credentials or internal host details. **Prevention:** Add a bounded connection timeout, operational alerting, and an integration test for the documented failure behavior. Review whether retry is safe for this write and use an idempotency design if clients may repeat it.

The exact error policy depends on the application contract. The important habits are to keep sensitive details out of client responses, retain enough server-side diagnostics to investigate, and make retries safe before enabling them.

## 7. What to learn next

Choose one small project and improve it in a deliberate order:

1. Rebuild the capstone without following every line. Use the chapter map only when you need a reference.
2. Add one feature at a time, such as book categories, a search filter, or a user-owned reading list.
3. For each feature, write down the API behavior first: request, response, validation, error cases, and authorization rule.
4. Add tests for the behavior before relying on manual clicks.
5. Add a database migration and check that a fresh database can be built from migrations alone.
6. Practice operating the service: inspect logs, health, configuration, and failure behavior.
7. Read the official documentation for the Spring Boot, Spring Framework, Spring Security, and Java versions used by the project. APIs and defaults can change between releases.

Good follow-up topics include deeper Java, SQL query planning, database indexing, secure session or token design, messaging, caching, distributed systems, cloud deployment, and performance testing. Learn them when a project gives you a concrete reason; do not add complexity merely to use a fashionable tool.

## 8. Course completion checklist

- [ ] I can run the project from a clean checkout.
- [ ] I can explain the request path from controller to service to repository and back.
- [ ] I can describe the purpose of DTOs, validation, transactions, and migrations.
- [ ] I can distinguish authentication from authorization and identify public routes.
- [ ] I can run tests and explain what each important test protects.
- [ ] I can find useful logs and check the application's health without exposing secrets.
- [ ] I can package the app and explain its runtime configuration.
- [ ] I can reproduce a defect, isolate its cause, fix it, and add a check to prevent recurrence.

Finishing the notes is a starting point. The durable skill is being able to explain a behavior, verify it with a small example, and improve it safely when the application changes.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot); [Spring guides](https://spring.io/guides)
