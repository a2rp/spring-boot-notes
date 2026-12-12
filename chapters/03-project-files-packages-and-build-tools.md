# 03. Project Files, Packages, and Build Tools

## Learning goals

This chapter teaches you to navigate a generated Spring Boot project, place code in predictable packages, understand the role of Maven, and run the main build commands. Knowing where a file belongs prevents many “Spring cannot find my class” errors.

## Read the project tree

~~~text
library-api/
├── pom.xml
├── mvnw
├── mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/example/library/
    │   │   ├── LibraryApplication.java
    │   │   ├── web/BookController.java
    │   │   ├── service/BookService.java
    │   │   └── data/BookRepository.java
    │   └── resources/
    │       └── application.properties
    └── test/
        ├── java/com/example/library/
        │   └── web/BookControllerTest.java
        └── resources/
~~~

`src/main/java` holds Java application code. `src/main/resources` holds runtime resources such as application configuration, templates, and static files. `src/test/java` holds Java tests; matching its package with the application makes test classes easy to find. `src/test/resources` holds test-only configuration and fixtures. The `pom.xml` file tells Maven how to compile, test, and package the application.

## Packages and component scanning

Java package declarations should match the folder structure. This file:

~~~text
src/main/java/com/example/library/service/BookService.java
~~~

begins with:

~~~java
package com.example.library.service;
~~~

If `LibraryApplication` is in `com.example.library`, the default component scan searches that package and its child packages. If you accidentally place `BookService` in `org.other.service`, Spring may not discover it. Keep the root package focused on this application and avoid putting every class in the default package.

Packages can group by technical role (`web`, `service`, `data`) or by feature (`books`, `members`). For a beginner course, role-based packages are easy to see. In a larger application, feature-based grouping can keep each feature's controller, service, and repository close together. The most important rule is that dependencies point inward: a controller can call a service; a service can call a repository; a repository should not call a controller.

## What Maven does

Maven resolves dependencies, compiles source code, runs tests, and creates a packaged artifact. The Maven Wrapper uses the version declared by the project, which makes local builds and CI builds more consistent. Use the wrapper from the project root:

~~~powershell
.\mvnw.cmd test
.\mvnw.cmd package
~~~

~~~sh
./mvnw test
./mvnw package
~~~

The `test` phase compiles the project and runs tests. `package` runs earlier phases and creates a JAR under `target/`. The Spring Boot Maven plugin can repackage that JAR so it can run with `java -jar target/library-api-0.0.1-SNAPSHOT.jar` (the exact filename comes from the build file).

## Dependencies in `pom.xml`

Dependencies describe libraries your code uses. A web dependency adds MVC and server support; a test dependency adds test tools. Spring Initializr writes the correct dependency names for the selected version. With the Boot parent or BOM, managed libraries normally do not need explicit versions:

~~~xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
~~~

Starter names can change between major Boot releases. Prefer what Initializr generates, and check the matching reference documentation before copying older examples. Do not add two different JSON libraries or duplicate web stacks without understanding why.

## Resources and configuration

Place `application.properties` in `src/main/resources`. A simple file might contain:

~~~properties
spring.application.name=library-api
server.port=8080
~~~

Do not store passwords or API keys there if the file will be committed. Use environment variables or a protected secret store. Static public assets belong in a designated static resource folder; private uploaded documents need protected storage, covered later.

## Exercises

1. Where should `BookService.java` live if its package is `com.example.library.service`?
2. Where does `application.properties` belong?
3. Which command runs tests on Windows and which on macOS/Linux?
4. What does `mvnw` help keep consistent?
5. Why should a service not depend on a controller?

### Answers

1. `src/main/java/com/example/library/service/BookService.java`.
2. `src/main/resources/application.properties`.
3. Windows PowerShell: `.\mvnw.cmd test`; macOS/Linux: `./mvnw test`.
4. The Maven distribution/version used by the project.
5. The service is application logic; depending on HTTP code couples it to one delivery mechanism and makes reuse and testing harder.

## Challenge: add a small service and test

Create a `GreetingService` in a `service` package that returns `"Hello, " + name`. Add a unit test under the matching test package and run only that test.

### Challenge answer

~~~java
package com.example.library.service;

class GreetingService {
    String greet(String name) {
        return "Hello, " + name;
    }
}
~~~

~~~java
package com.example.library.service;

class GreetingServiceTest {
    @Test
    void greetsByName() {
        assertEquals("Hello, Mina", new GreetingService().greet("Mina"));
    }
}
~~~

Place the test under `src/test/java/com/example/library/service`. Run `./mvnw -Dtest=GreetingServiceTest test` or the Windows wrapper equivalent. This test needs no Spring context because the service is a plain Java class.

## Key takeaways

- Keep Java source, resources, and tests in their standard folders.
- Match package names to folder paths and place Spring components beneath the application package.
- Use Maven Wrapper commands from the project root.
- Add only needed dependencies and use versions compatible with your Boot release.
- Test plain business logic without starting Spring when possible.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
