# 04. Inversion of Control and Dependency Injection

## Learning goals

After this chapter you should be able to explain a Spring bean, describe inversion of control, use constructor injection, recognize common component annotations, and write a test that does not need to start Spring.

## The problem with constructing every dependency yourself

Suppose a controller creates its service directly:

~~~java
class BookController {
    private final BookService service = new BookService();
}
~~~

This looks simple, but it creates tight coupling. If BookService later needs a repository, the controller must know how to construct that repository too. A test cannot easily replace the service with a fake. If several classes create their own service, they may have separate state or configuration.

Spring reverses this responsibility. Your classes describe what they need; the framework creates the objects and supplies those dependencies. This is called inversion of control (IoC). Dependency injection (DI) is the common way Spring performs it.

## Beans and component scanning

A bean is an object managed by Spring's application context. Common annotations mark classes for discovery:

- `@Component`: a general-purpose Spring-managed class.
- `@Service`: communicates that the class contains application or business logic.
- `@Repository`: marks a persistence component and participates in data-access exception translation.
- `@Controller` / `@RestController`: handles web requests; the latter writes return values as response data.

These annotations are specializations of component registration and are found by component scanning. A class outside the scan path will not be available for injection. Put your main application class in a parent package of the components, as covered in Chapter 03.

## Prefer constructor injection

~~~java
@Service
class GreetingService {
    String greet(String name) {
        return "Hello, " + name;
    }
}

@RestController
@RequestMapping("/api/greetings")
class GreetingController {
    private final GreetingService greetings;

    GreetingController(GreetingService greetings) {
        this.greetings = greetings;
    }

    @GetMapping("/{name}")
    GreetingResponse greet(@PathVariable String name) {
        return new GreetingResponse(greetings.greet(name));
    }
}

record GreetingResponse(String message) {}
~~~

Spring sees that GreetingController needs a GreetingService and passes the bean to its constructor. If a class has one constructor, Spring can use it without `@Autowired`. The `final` field makes the required dependency visible and prevents it from changing after construction.

Constructor injection has practical benefits:

1. Required dependencies are listed in one place.
2. A class cannot be created in an invalid state without its required collaborators.
3. Tests can construct the class directly with a real or fake dependency.
4. It discourages large classes with too many responsibilities; a constructor with many parameters is a useful design warning.

Avoid field injection for application code. It hides dependencies and makes plain unit tests harder. Also avoid calling `new` for a dependency that Spring is expected to manage. Use `new` for ordinary values and simple objects that do not need Spring lifecycle or configuration.

## Inject an interface when behavior can vary

Suppose greetings need translation. A service can depend on an interface rather than a specific implementation:

~~~java
interface GreetingFormatter {
    String format(String name);
}

@Component
class EnglishGreetingFormatter implements GreetingFormatter {
    public String format(String name) { return "Hello, " + name; }
}
~~~

The service constructor can request `GreetingFormatter`. If there is exactly one bean of that type, Spring injects it. If there are two implementations, Spring cannot guess. Use `@Qualifier("englishGreetingFormatter")` at the injection point or mark the intended default with `@Primary`. Prefer explicit names when the choice matters.

## Unit test without Spring

~~~java
class GreetingServiceTest {
    @Test
    void includesTheName() {
        GreetingService service = new GreetingService();
        assertEquals("Hello, Mina", service.greet("Mina"));
    }
}
~~~

This test creates the plain Java service directly. No application context is needed because the service has no framework-managed dependencies. If the service later depends on a repository, construct it with a fake repository or use a mocking library.

## Common errors and fixes

- **No qualifying bean:** verify the class has a component annotation, is under the component-scan package, and implements the requested type.
- **Multiple matching beans:** choose one with a qualifier or primary marker.
- **Circular dependency:** A needs B while B needs A. Refactor responsibilities so the dependency points in one direction.
- **Service is null:** do not construct a Spring component manually with `new` in application code; let Spring create and inject it.
- **A constructor has many dependencies:** consider splitting the class into smaller responsibilities instead of hiding dependencies.

## Exercises

1. In simple words, what does dependency injection do?
2. Why is constructor injection usually preferred over field injection?
3. What does `@Service` tell Spring and other developers?
4. What should you do if two beans implement the same interface?
5. Why can a plain unit test create a service with `new` but application code should not do that for Spring-managed services?

### Answers

1. It supplies an object with the collaborators it needs instead of requiring it to find or create them itself.
2. Dependencies are explicit, required, easy to test, and can be stored in final fields.
3. The class is a Spring-managed component representing application or business logic.
4. Select deliberately with `@Qualifier` or mark the default with `@Primary`.
5. A unit test is deliberately controlling object construction; production code should use Spring's configured bean so lifecycle, configuration, and shared dependencies are consistent.

## Challenge: inject a clock for testable time

Create a service that returns the current UTC year. Avoid directly calling the system clock inside the method so tests can control time.

### Challenge answer

~~~java
@Service
class YearService {
    private final Clock clock;

    YearService(Clock clock) {
        this.clock = clock;
    }

    int currentYear() {
        return Year.now(clock).getValue();
    }
}
~~~

Register a production bean that returns `Clock.systemUTC()`. In a unit test, pass `Clock.fixed(Instant.parse("2025-01-01T00:00:00Z"), ZoneOffset.UTC)` and assert that the result is 2025. The fixed clock makes the test deterministic even when it runs years later.

## Key takeaways

- Spring's container manages beans and connects their dependencies.
- Constructor injection makes required collaborators explicit and testable.
- Component scanning must include the package containing each component.
- Qualifier and primary annotations resolve multiple-bean choices.
- A plain Java class can often be unit-tested without starting Spring.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
