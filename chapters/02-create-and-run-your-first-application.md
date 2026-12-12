# 02. Create and Run Your First Application

## Generate the project

Open Spring Initializr, select Maven, Java, and a Spring Boot release that supports your installed JDK. Add the web dependency, generate the project, unzip it, and open its root folder in your editor. The generated Maven Wrapper runs the project's chosen Maven version.

## Start with an entry point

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

The main method starts Spring. The annotation enables configuration, auto-configuration, and component scanning from this package downward. A web dependency also starts an embedded server.

## Add a greeting endpoint

~~~java
package com.example.library;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
class HelloController {
    @GetMapping("/hello")
    String hello() {
        return "Hello, learner!";
    }
}
~~~

Run from the project root with ./mvnw spring-boot:run or .\mvnw.cmd spring-boot:run on Windows. Visit http://localhost:8080/hello. Stop the server with Ctrl+C.

## Exercises and answers

1. What starts the application context? Answer: SpringApplication.run.
2. What URL should you open? Answer: http://localhost:8080/hello.
3. Why use the generated wrapper? Answer: it runs the Maven version selected for the project without requiring a global install.

## Challenge: personalize the response

Change the method to return your name and verify it in the browser. Answer example: return "Hello, Ashish!"; restart the application and request /hello again. The exact greeting is your choice.

## Troubleshooting

If port 8080 is busy, set server.port=8081 in application.properties and visit port 8081. If the server fails before starting, read the first clear error near the bottom of the terminal output and confirm the JDK matches the selected Spring Boot release.
