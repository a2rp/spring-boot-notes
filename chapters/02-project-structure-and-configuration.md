# 2. Project Structure and Configuration

[Back to the notes index](../README.md)

| Previous | Index | Next |
|:--|:--|:--|
| [Foundations](01-foundations-and-first-application.md) | [Course contents](../README.md#core-topics) | [Beans and dependency injection](03-beans-and-dependency-injection.md) |

## Why structure matters

A predictable folder layout helps you find code and lets Spring discover components. Keep Java source, tests, resources, and build files in their standard places unless you have a clear reason to change them.

~~~text
spring-notes-app/
├── pom.xml
├── mvnw                 # Maven wrapper for macOS/Linux
├── mvnw.cmd             # Maven wrapper for Windows
└── src/
    ├── main/
    │   ├── java/com/example/notes/
    │   │   ├── NotesApplication.java
    │   │   ├── web/
    │   │   ├── service/
    │   │   └── data/
    │   └── resources/
    │       ├── application.properties
    │       └── static/
    └── test/
        ├── java/com/example/notes/
        └── resources/
~~~

`src/main/java` contains application code. `src/main/resources` contains runtime resources such as configuration and static files. `src/test/java` contains tests. `pom.xml` declares dependencies and build settings. The wrapper pins the Maven distribution for the project, so teammates can build without manually installing that exact Maven release.

## Use packages to show responsibilities

Java packages are reflected by folders. For example, `com.example.notes.web.GreetingController` belongs under `src/main/java/com/example/notes/web`. A common beginner-friendly grouping is `web` for request handlers, `service` for use cases and business rules, and `data` or `repository` for persistence. Keep the application class in `com.example.notes` so Spring's default component scan can find child packages.

## Put settings in configuration

Do not hard-code settings that change between machines or environments. Put safe defaults in `src/main/resources/application.properties`:

~~~properties
server.port=8080
spring.application.name=reading-list
app.catalog.page-size=20
app.catalog.title=Learning shelf
~~~

Property names are commonly lowercase and separated with dots. A deployment can override a property using an environment variable such as `SERVER_PORT=8081` or `APP_CATALOG_PAGE_SIZE=50`. Higher-priority property sources override the file's default. This lets development use one port while a deployment chooses another.

## Bind related settings to a typed object

For a few values, `@Value` is enough. For a group of related settings, `@ConfigurationProperties` makes them easier to discover and validate.

~~~java
package com.example.notes.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.catalog")
public record CatalogProperties(int pageSize, String title) {}
~~~

Enable scanning once on the application class:

~~~java
@SpringBootApplication
@ConfigurationPropertiesScan
public class NotesApplication { /* main method */ }
~~~

The `app.catalog.page-size` property binds to `pageSize`; relaxed binding maps the kebab-case property name to the Java record component. Add validation when values must satisfy rules, such as a positive page size. The validation starter and annotations are covered in the validation chapter.

## Use profiles for environment differences

Profiles activate environment-specific configuration without forking application code. For example, `application-dev.properties` might point to a local database, while production reads its database URL and credentials from protected environment settings.

~~~properties
# application-dev.properties
server.port=8081
logging.level.com.example.notes=DEBUG
~~~

Activate a profile with `SPRING_PROFILES_ACTIVE=dev` or `--spring.profiles.active=dev`. Profiles describe configuration, not separate versions of the program. Never put real credentials in a checked-in profile file.

## Keep secrets out of Git

Commit placeholders and documentation, not passwords, tokens, or private keys. For local development use environment variables or a local ignored file. In deployed environments use the platform's secret manager. If a secret is committed accidentally, deleting the line is not enough: rotate the exposed credential because Git history may still contain it.

## Exercises

1. Identify where a controller, its test, and `application.properties` belong.
2. Set the default server port to 8090, then override it with `SERVER_PORT=8091`.
3. Add `app.catalog.page-size=25` and bind it to a `CatalogProperties` record.
4. Explain why `NotesApplication` should usually be in a parent package of controllers.

### Exercise answers

1. Controller: `src/main/java`; its test: matching package under `src/test/java`; properties: `src/main/resources/application.properties`.
2. Put `server.port=8090` in the properties file, then start with the environment variable set to 8091. The environment value takes precedence.
3. Add the property and scan for configuration-properties classes. The record component is `int pageSize`.
4. The default component scan begins at the application class's package and searches its children.

## Challenge: configure a page size safely

Set a page size default of 20, override it with an environment variable, and reject a negative value. For a full solution, add Spring Boot's validation support and annotate the record component with `@Min(1)` and the record with `@Validated`.

### Challenge answer

~~~java
import jakarta.validation.constraints.Min;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "app.catalog")
public record CatalogProperties(@Min(1) int pageSize, String title) {}
~~~

~~~properties
app.catalog.page-size=20
app.catalog.title=Learning shelf
~~~

Set `APP_CATALOG_PAGE_SIZE=40` in the environment to override 20. If the value is 0 or negative, configuration validation should fail early with a clear startup error instead of allowing a broken value into the app.

## Key takeaways

- Standard folders make source, resources, tests, and build settings easy to locate.
- Put the application class high enough in the package tree for component scanning.
- Keep defaults in configuration and use environment-specific overrides.
- Bind related settings to a typed configuration object.
- Store secrets outside source control and rotate them if exposed.

| Previous | Index | Next |
|:--|:--|:--|
| [Foundations](01-foundations-and-first-application.md) | [Course contents](../README.md#core-topics) | [Beans and dependency injection](03-beans-and-dependency-injection.md) |
