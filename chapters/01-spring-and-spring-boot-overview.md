# 01. Spring and Spring Boot

## The simple idea

Spring Framework provides tools for building Java applications, including a container that creates and connects objects. Spring Boot builds on Spring and reduces setup work with sensible defaults, dependency bundles called starters, and an embedded server for web applications.

You still write ordinary Java classes and decide what the application should do. Boot helps configure common infrastructure around them. It is not a replacement for Java or a no-code tool.

## A useful mental model

Imagine a small library application. A controller receives a web request, a service applies rules such as "a title is required," and a repository stores a book. Spring creates these components and connects them. Boot configures common web and database pieces when their dependencies are present.

## Example: choose dependencies

For a first REST API, generate a Maven project with Spring Initializr and add Spring MVC plus test support. Add a database starter only when you reach database chapters. Starting small makes errors easier to understand.

~~~text
Browser or API client -> Controller -> Service -> Repository -> Database
                           response <-        <-          <-
~~~

The diagram is a common shape, not a rule that every application must use. A tiny example may only need a controller.

## Exercises and answers

1. What does Spring provide? Answer: application building blocks such as dependency injection and web support.
2. What does Boot add? Answer: convenient setup, auto-configuration, starters, and tools for running and packaging.
3. Must every application have a database? Answer: no; add persistence only when the feature needs it.

## Challenge: identify the layers

A request asks to add a book and rejects a duplicate ISBN. Where should each job go? Answer: the controller parses the HTTP request, the service enforces the duplicate rule, and the repository queries or saves database records.

## Version note

Spring Boot requirements and starter names can change. Check the official Spring Boot documentation for the Java version and dependency names that match the release you select.
