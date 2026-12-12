# 01. Spring and Spring Boot: The Big Picture

## Learning goals

By the end, you should be able to explain what Spring Framework does, what Spring Boot adds, what a starter is, and how a request travels through a small application. You will also see why we start with a simple endpoint before adding a database or security.

## Why frameworks exist

Imagine writing a web application without a framework. You would need to open network connections, parse every HTTP request, convert JSON, select a Java method, create all required objects, read configuration, and handle errors. Repeating this plumbing in every project would leave little time for the actual feature.

Spring Framework supplies reusable building blocks. Its container creates selected Java objects and connects them. It also has modules for web requests, database access, transactions, and other common work. A Spring-managed object is called a bean. The container that manages beans is commonly called the application context.

Spring Boot builds on Spring and makes a common project easier to start and operate. It offers:

- **Auto-configuration:** conditional defaults for components suggested by the libraries and settings in your project.
- **Starters:** dependency bundles for common tasks, such as a web application or testing.
- **Embedded server support:** a web application can start its server in the same process.
- **Build and packaging conventions:** a wrapper and plugin help run tests and produce an application package.
- **Operational integrations:** optional health and metrics features can be added and secured deliberately.

Boot is not a replacement for Java, and auto-configuration is not magic. If you add a web dependency, Boot can configure web infrastructure. If you add database libraries, it can configure a connection from the settings you provide. It does not design your tables or decide whether a customer is allowed to borrow a book. You write that behavior.

## Follow a request

Suppose a reader asks for book 12:

~~~text
Client --GET /api/books/12--> Controller
                                  |
                                  v
                              BookService
                                  |
                                  v
                           BookRepository ---> Database
Client <--200 JSON response-- Controller <--- BookView
~~~

The controller is the HTTP boundary. It reads the request and chooses the response. The service performs the use case and checks business rules. The repository loads or saves records. The database persists them. The response model is converted to JSON. A tiny read-only endpoint may not need all these layers; introduce a layer when it has a useful responsibility.

Example: when adding a book, the controller can accept a JSON DTO, the service can reject a duplicate ISBN, the repository can save the entity, and the controller can return `201 Created`. Each part has one main job, so the rule can be tested without sending an HTTP request.

## Choose only the dependencies you need

Spring Initializr generates the project skeleton. Select Maven or Gradle, Java, and a Spring Boot version compatible with your JDK. Add web and test support for your first endpoint. Add validation only when validating request data, a database starter when storing records, and security when protecting routes. Avoid adding every starter up front; unnecessary dependencies add configuration, maintenance, and security work.

Dependency versions are managed by Boot when you use its supported build setup. In most beginner projects, use the versions produced by Initializr instead of writing a version beside every dependency. Java and starter requirements change over time, so check the official documentation for the Boot version you choose.

## Example: endpoint without a database

~~~java
@RestController
class WelcomeController {
    @GetMapping("/welcome")
    WelcomeMessage welcome() {
        return new WelcomeMessage("Welcome to the library");
    }
}

record WelcomeMessage(String message) {}
~~~

Boot starts the application, Spring maps `GET /welcome` to the method, and the JSON converter serializes the record. There is no database because a fixed greeting has no persistent data. That is a complete, reasonable first feature.

## Example: when a service helps

If the message depends on rules, move those rules into a service:

~~~java
@Service
class WelcomeService {
    String messageFor(boolean firstVisit) {
        return firstVisit ? "Welcome!" : "Welcome back!";
    }
}
~~~

The controller can inject this service and call it. The service can be unit-tested without starting the web server. Chapter 04 explains dependency injection and the later service chapter explains use-case boundaries.

## Common misunderstandings

1. **“Boot is the same thing as Spring Framework.”** Boot is built on Spring and adds conventions and convenient setup.
2. **“Auto-configuration means I cannot change anything.”** Defaults can be replaced with application settings or explicit configuration.
3. **“A starter is a special language.”** A starter is a dependency bundle.
4. **“Every endpoint needs a database.”** A database is useful for persistent data, not a static response.
5. **“More dependencies mean more capability for free.”** Dependencies have operational, security, and maintenance costs.

## Exercises

1. In your own words, what is a Spring bean?
2. Which layer should decide whether a book can be borrowed?
3. Why does Spring Boot have starters?
4. Does auto-configuration prevent explicit configuration?
5. A fixed `/welcome` message is requested. What is the smallest useful design?

### Answers

1. A bean is an object that the Spring application context creates and manages.
2. The service should enforce the borrow rule; a controller handles HTTP, while a repository handles persistence.
3. Starters gather the dependencies commonly needed for one task so setup is simpler and versions work together.
4. No. Auto-configuration supplies conditional defaults that can be overridden.
5. A controller returning a response is enough. Add a service or database only if a real responsibility requires one.

## Challenge: design a “book of the day” endpoint

Return a fixed book-of-the-day response. Decide whether you need a database. Then write the minimal controller and explain when you would introduce a service.

### Challenge answer

For a fixed response, a controller-only version is enough:

~~~java
@RestController
class DailyBookController {
    @GetMapping("/api/book-of-the-day")
    BookView bookOfTheDay() {
        return new BookView(1, "The Hobbit", "J. R. R. Tolkien");
    }
}

record BookView(long id, String title, String author) {}
~~~

There is no database because the sample value is fixed. If the choice becomes date-dependent, shared by several endpoints, or loaded from storage, move that work into a service and repository. Keep the public response as a DTO rather than exposing a database entity.

## Key takeaways

- Spring manages application objects; Spring Boot simplifies setup around Spring.
- Starters group dependencies and auto-configuration supplies conditional defaults.
- Controllers, services, and repositories have different responsibilities.
- Add infrastructure when the feature needs it, not merely because it exists.
- Use Initializr and the official requirements for the Boot/JDK versions in your project.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
