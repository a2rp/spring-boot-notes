# 04. Inversion of Control and Dependency Injection

## What is a bean?

A bean is an object managed by Spring. Instead of constructing every service manually, Spring creates selected objects and supplies their dependencies. This is inversion of control: the framework manages object creation while your classes focus on their work.

Dependency injection means giving an object the other objects it needs. Prefer constructor injection because required dependencies are visible and can be final.

## Example

~~~java
import org.springframework.stereotype.Service;

@Service
class GreetingService {
    String greet(String name) {
        return "Hello, " + name;
    }
}

@RestController
class GreetingController {
    private final GreetingService service;

    GreetingController(GreetingService service) {
        this.service = service;
    }

    @GetMapping("/greet/{name}")
    String greet(@PathVariable String name) {
        return service.greet(name);
    }
}
~~~

Spring discovers the service and controller through their annotations, creates both, then calls the controller constructor with the service. Avoid creating a second service with new inside the controller; that bypasses Spring's managed instance.

## Common annotations

@Component marks a general managed class. @Service communicates business logic. @Repository marks a persistence component. @Controller and @RestController handle web requests. They are specialized component annotations and are discovered by component scanning.

## Exercises and answers

1. Why use constructor injection? Answer: dependencies are explicit, required, and easy to provide in a unit test.
2. What makes GreetingService a bean? Answer: @Service and component scanning.
3. What if two beans implement the same interface? Answer: Spring needs a selection such as @Qualifier or @Primary.

## Challenge: test without starting Spring

Create GreetingService directly in a unit test and assert greet("Mina") returns "Hello, Mina". Answer: instantiate GreetingService with its default constructor, call greet, then assert the returned string. This simple test is possible because the service does not depend on hidden framework state.
