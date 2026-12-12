# 02. Create and Run Your First Application

## Learning goals

In this chapter you will generate a small project, identify its entry point, add a web endpoint, run the server, call it, and write a first test. The goal is to understand how the pieces fit together rather than memorize annotations.

## Generate a starter project

Open [Spring Initializr](https://start.spring.io/) and select a build system, Java, and a Spring Boot version compatible with the JDK installed on your computer. Choose a clear group such as `com.example` and an artifact such as `library-api`. Add Spring MVC for web endpoints and Spring Boot's test support. Do not add database or security dependencies until their chapters; fewer moving parts make the first run easier to debug.

Generate and download the ZIP. Extract it, open the extracted folder in your editor, and make sure the terminal is at the folder containing `pom.xml`. The project includes a Maven Wrapper (`mvnw` and `mvnw.cmd`) so team members do not have to install the same Maven version globally.

## Understand the application entry point

Initializr creates a class similar to this:

~~~java
package com.example.library;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LibraryApplication {
    public static void main(String[] args) {
        SpringApplication.run(LibraryApplication.class, args);
    }
}
~~~

Java starts at `main`. `SpringApplication.run` creates the application context and starts the application. `@SpringBootApplication` combines configuration, auto-configuration, and component scanning. Component scanning starts in `com.example.library` and searches child packages, so put controllers and services beneath it, for example `com.example.library.web` and `com.example.library.service`.

When a web starter is present, Boot configures an embedded server. You do not need to install a separate server just to run the app locally.

## Add your first endpoint

Create `src/main/java/com/example/library/web/HelloController.java`:

~~~java
package com.example.library.web;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {
    @GetMapping("/hello")
    public Greeting hello() {
        return new Greeting("Hello, learner!");
    }
}

record Greeting(String message) {}
~~~

`@RestController` registers this class as a web component. `@GetMapping` connects an HTTP GET request to a Java method. The method returns a record, and Spring's configured JSON support converts it into a response body. The response should look like `{"message":"Hello, learner!"}`.

## Run and call the app

From the project root, run:

~~~powershell
.\mvnw.cmd spring-boot:run
~~~

~~~sh
./mvnw spring-boot:run
~~~

Wait until the startup log says the application is running. Then use a browser or another terminal:

~~~sh
curl -i http://localhost:8080/hello
~~~

Expected result: status 200 and a JSON body containing the greeting. The server keeps running in its terminal; stop it with Ctrl+C. To run tests, use `.\mvnw.cmd test` on Windows or `./mvnw test` on macOS/Linux.

## Add a focused test

A first test can check the Java method directly:

~~~java
class HelloControllerTest {
    @Test
    void returnsGreeting() {
        HelloController controller = new HelloController();
        assertEquals("Hello, learner!", controller.hello().message());
    }
}
~~~

This is a plain unit test. Later chapters show a web test that also verifies URL mapping, JSON conversion, and HTTP status.

## Common startup problems

- **Port 8080 is already in use:** set `server.port=8081` in `src/main/resources/application.properties`, restart, and call port 8081.
- **The wrapper is missing:** confirm you extracted the whole ZIP and are in the directory containing the wrapper and `pom.xml`.
- **Java version error:** check `java -version` and use a JDK supported by the selected Boot version.
- **404 response:** check the URL spelling, that the server finished starting, and that the controller is under the application package.
- **Compilation error:** compare package declarations with folder paths and imports; Java package names are case-sensitive.

## Exercises

1. Generate a Maven project with only web and test dependencies. Which file describes its dependencies?
2. Change the greeting to `Welcome to my first API`. What should the JSON body contain?
3. If the port is changed to 8081, what URL should you call?
4. Why should the controller package be under the package containing `LibraryApplication`?
5. What does `@GetMapping("/hello")` connect?

### Answers

1. The Maven build file is `pom.xml`.
2. `{"message":"Welcome to my first API"}`.
3. `http://localhost:8081/hello`.
4. The default component scan starts at the application class's package and searches child packages.
5. It maps an HTTP GET request for `/hello` to the annotated Java method.

## Challenge: add a second endpoint

Add `GET /api/status` that returns JSON with `status` set to `"ready"` and `version` set to `1`. Then call it with curl.

### Challenge answer

~~~java
record StatusResponse(String status, int version) {}

@GetMapping("/api/status")
StatusResponse status() {
    return new StatusResponse("ready", 1);
}
~~~

Place the method in a `@RestController` class, restart the application, and call `http://localhost:8080/api/status`. The response is `{"status":"ready","version":1}`. A useful extension is to write a test for the method and then add a web test for the URL mapping.

## Key takeaways

- Initializr creates a project skeleton and wrapper commands.
- The application class starts the Spring context and defines a component-scan root.
- A web controller maps a URL and HTTP method to Java code.
- Run the app and test it from the project root; read startup errors carefully.
