# 03. Project Files, Packages, and Build Tools

## Find the important folders

~~~text
src/main/java/             application Java classes
src/main/resources/        configuration and runtime resources
src/test/java/             automated tests
pom.xml                    Maven dependencies and build settings
mvnw, mvnw.cmd             project Maven wrappers
~~~

Keep tests in a package that mirrors the application package. Put configuration in resources rather than scattering environment values through Java code.

## Packages organize responsibilities

A package is both a namespace and a folder path. For example, com.example.library.web.BookController belongs under src/main/java/com/example/library/web. A beginner-friendly layout might have web, service, data, and config packages. Place LibraryApplication in com.example.library so Spring's default scan finds the child packages.

## Maven dependency example

A dependency goes inside the dependencies section in pom.xml. The Spring Boot parent manages versions for supported libraries, so a managed dependency normally does not need an explicit version.

~~~xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
~~~

Use the starter name provided by Initializr for your selected Boot version. Maven downloads declared libraries and builds the application. Common commands are ./mvnw test and ./mvnw package; use .\mvnw.cmd on Windows.

## Exercises and answers

1. Where does application.properties belong? Answer: src/main/resources.
2. Where should a controller test go? Answer: src/test/java, in a matching package.
3. What does pom.xml describe? Answer: project dependencies and build configuration.

## Challenge: add a package

Create a service package and a class called BookService. Answer: create src/main/java/com/example/library/service/BookService.java and start with package com.example.library.service;. Keep the application class above it in the package hierarchy so scanning can find it.

## Remember

Standard layout helps other Java developers recognize your project. Keep responsibilities clear, declare libraries in the build file, and use the wrapper commands shown by your operating system.
