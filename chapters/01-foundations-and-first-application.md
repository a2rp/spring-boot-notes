# 1. Spring Boot Foundations and Your First Application

[Back to the notes index](../README.md)

| Previous | Index | Next |
|:--|:--|:--|
| [Notes index](../README.md) | [Course contents](../README.md#core-topics) | [Project structure and configuration](02-project-structure-and-configuration.md) |

## What Spring Boot does

Spring is a Java framework for building applications. The Spring Framework provides the core container, dependency injection, web tools, and other building blocks. Spring Boot makes a Spring project quicker to start by choosing sensible defaults, configuring common components from the dependencies you add, and providing tools to run and package the application.

Boot does not remove Java or hide the application. You still write classes, choose responsibilities, and decide how data flows. For example, a web request can pass through a controller, a service, and a repository. Boot helps connect and configure those pieces.

Think of a project as a kitchen: Spring provides the equipment; Boot sets up the common appliances so you can start cooking sooner. You still choose the recipe and ingredients.

## Before you start

These notes assume basic Java syntax and using a terminal. The examples use Java 21 and Maven. Spring Boot 4.1.2 is used in the project configuration shown below; check the official Spring Boot requirements when starting a new project because supported versions change. You can create a project at [Spring Initializr](https://start.spring.io/) by selecting Maven, Java, the Boot version, and the dependencies you need.

## Create a small Maven project

For an MVC web application on Spring Boot 4, select the Web MVC starter and the matching test starter. The Boot parent manages compatible versions of its dependencies, so do not add a separate version to each managed dependency.

~~~xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.1.2</version>
    <relativePath/>
</parent>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
~~~

The Initializr-generated Maven wrapper lets you run Maven without installing a matching Maven version globally. On Windows, use `mvnw.cmd`; on macOS or Linux, use `./mvnw`.

## The application entry point

~~~java
package com.example.notes;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class NotesApplication {
    public static void main(String[] args) {
        SpringApplication.run(NotesApplication.class, args);
    }
}
~~~

`main` is the ordinary Java starting point. `SpringApplication.run` creates the Spring application context. The context is an object registry that creates and connects application components. When a web dependency is present, Boot also configures and starts an embedded web server.

`@SpringBootApplication` is a convenient combination of three ideas:

- `@Configuration` marks the class as a source of application configuration.
- `@EnableAutoConfiguration` asks Boot to configure common components based on dependencies and settings.
- `@ComponentScan` searches this package and its child packages for Spring components.

Put the entry-point class near the top of your application's package tree. For example, if it is in `com.example.notes`, a controller in `com.example.notes.web` is found by the default component scan.

## Add a first HTTP endpoint

~~~java
package com.example.notes;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
class GreetingController {
    @GetMapping("/api/greeting")
    GreetingResponse greeting() {
        return new GreetingResponse("Hello, Spring Boot");
    }
}

record GreetingResponse(String message) {}
~~~

`@RestController` tells Spring that this class handles web requests and that its return values should be written as response data. `@GetMapping` maps an HTTP GET request to a Java method. A Java record is a compact way to define immutable data; Spring's JSON support converts the returned record to JSON.

Start the app from the project root:

~~~sh
./mvnw spring-boot:run
~~~

~~~powershell
./mvnw.cmd spring-boot:run
~~~

In another terminal, call the endpoint:

~~~sh
curl http://localhost:8080/api/greeting
~~~

Expected response:

~~~json
{"message":"Hello, Spring Boot"}
~~~

The default port is 8080. You can change it in `src/main/resources/application.properties` with `server.port=8081`.

## A simple first test

~~~java
package com.example.notes;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
class GreetingControllerTest {
    @Autowired
    GreetingController controller;

    @Test
    void greetingContainsAMessage() {
        assertThat(controller.greeting().message()).isEqualTo("Hello, Spring Boot");
    }
}
~~~

This test starts the application context and checks the greeting method. Later chapters show faster focused tests for web endpoints and service logic.

## Common beginner questions

- **Is Spring Boot a replacement for Spring?** No. Boot builds on Spring Framework and simplifies common setup.
- **Does auto-configuration mean magic?** No. It is conditional configuration based on classpath dependencies and settings. You can inspect, customize, or replace it.
- **Why use an embedded server?** The app can start its own server, so you can run a web service with one command or packaged JAR.
- **What is a starter?** A dependency bundle for a common task, such as building an MVC web app or writing tests.
- **Why avoid versions on every dependency?** The Boot dependency management selects a tested set of compatible versions. Override only when you understand the compatibility impact.

## Exercises

1. Change the greeting text to your name and call the endpoint again.
2. Add a `GET /api/hello` mapping that returns `Hello from my first API`.
3. Change the server port to 8081 and identify the URL you should call.
4. Explain in one sentence what the application context does.

### Exercise answers

1. Return a new `GreetingResponse`, such as `new GreetingResponse("Hello, Ashish")`; restart and request `/api/greeting`.
2. Add `@GetMapping("/api/hello")` to a method returning the new text. With a `String` return value, `@RestController` writes the text as the response body.
3. Call `http://localhost:8081/api/greeting`.
4. It creates and connects the Spring-managed components used by the application.

## Challenge: make the greeting configurable

Add a property named `app.greeting` in `application.properties`, inject it into the controller with `@Value("${app.greeting:Hello, Spring Boot}")`, and return it. The part after `:` is a default value used when the property is absent. Try changing the property without changing Java code.

### Challenge answer

`src/main/resources/application.properties`:

~~~properties
app.greeting=Welcome to my API
~~~

Controller:

~~~java
import org.springframework.beans.factory.annotation.Value;

@RestController
class GreetingController {
    private final String greeting;

    GreetingController(@Value("${app.greeting:Hello, Spring Boot}") String greeting) {
        this.greeting = greeting;
    }

    @GetMapping("/api/greeting")
    GreetingResponse greeting() {
        return new GreetingResponse(greeting);
    }
}
~~~

The constructor keeps the configured value in the controller. For larger groups of related settings, use a configuration-properties class; that pattern appears in the configuration chapter.

## Key takeaways

- Spring provides the application framework; Boot simplifies setup and common configuration.
- The application entry point starts the Spring context.
- A web starter supplies the MVC infrastructure and embedded server.
- A controller maps HTTP requests to Java methods and returns response data.
- Run the example, make a small change, and call it yourself to make the concepts stick.

| Previous | Index | Next |
|:--|:--|:--|
| [Notes index](../README.md) | [Course contents](../README.md#core-topics) | [Project structure and configuration](02-project-structure-and-configuration.md) |
