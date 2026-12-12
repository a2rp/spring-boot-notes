# Spring Boot from Zero: Complete Beginner Study Notes

A hands-on learning path for building Java web applications with Spring Boot. The course starts with essential Java, terminal, and HTTP concepts, then moves through APIs, databases, security, testing, operations, and deployment. Each chapter is intended to contain beginner-friendly explanations, multiple worked examples, guided exercises with answers, and a solved challenge.

## Who these notes are for

These notes are for learners who know a little Java or are willing to learn Java concepts as they appear. You should be comfortable editing files and running commands in a terminal. Prior Spring experience is not required. The early chapters build vocabulary gradually; later chapters combine the ideas into a complete REST API.

## How to study

1. Read chapters in order. The course builds from a first application toward a complete service.
2. Type the examples instead of only copying them. Run them and observe the output.
3. Change one value, URL, or rule at a time. Predict the result before running the app.
4. Try each exercise before reading its answer. If an answer is unclear, make a small test project and verify it.
5. Complete the capstone using the earlier chapters as references.
6. Keep a small error log: record the error message, its cause, and the fix that worked.

## Tools and version guidance

You will need a JDK supported by the Spring Boot release you choose, a code editor, and a terminal. The examples use Maven Wrapper commands so Maven does not need to be installed globally. Generate a starter project with [Spring Initializr](https://start.spring.io/) and add dependencies only when a chapter needs them. Java and starter requirements change between Spring Boot releases; check the official Spring Boot documentation for the version selected for your project.

## Course map

| Chapter | Topic | Status |
|---|---|---|
| 00 | [Java, HTTP, and terminal basics](chapters/00-prerequisites-java-http-and-terminal.md) | Complete |
| 01 | [Spring and Spring Boot overview](chapters/01-spring-and-spring-boot-overview.md) | Complete |
| 02 | [Create and run your first application](chapters/02-create-and-run-your-first-application.md) | Complete |
| 03 | [Project files, packages, and build tools](chapters/03-project-files-packages-and-build-tools.md) | Complete |
| 04 | [Inversion of control and dependency injection](chapters/04-inversion-of-control-and-dependency-injection.md) | Complete |
| 05 | [Configuration properties and profiles](chapters/05-configuration-properties-and-profiles.md) | Complete |
| 06 | [HTTP and REST API basics](chapters/06-http-and-rest-api-basics.md) | Complete |
| 07 | [Controllers, routes, and request parameters](chapters/07-controllers-routes-and-request-parameters.md) | Complete |
| 08 | [JSON, DTOs, and response design](chapters/08-json-dtos-and-response-design.md) | Complete |
| 09 | [Input validation and user-friendly errors](chapters/09-input-validation-and-user-friendly-errors.md) | Complete |
| 10 | [Exception handling and API error format](chapters/10-exception-handling-and-api-error-format.md) | Complete |
| 11 | [Services, business rules, and layering](chapters/11-services-business-rules-and-layering.md) | Complete |
| 12 | [SQL basics and data modeling](chapters/12-sql-database-basics-and-data-modeling.md) | Complete |
| 13 | [JPA entities and Spring Data repositories](chapters/13-jpa-entities-and-spring-data-repositories.md) | Complete |
| 14 | [Queries, pagination, and sorting](chapters/14-queries-pagination-and-sorting.md) | Complete |
| 15 | [Transactions and data integrity](chapters/15-transactions-and-data-integrity.md) | Complete |
| 16 | [Schema migrations and database environments](chapters/16-schema-migrations-and-database-environments.md) | Complete |
| 17 | [Authentication, passwords, and Spring Security](chapters/17-authentication-passwords-and-spring-security.md) | Complete |
| 18 | [Authorization, roles, CORS, and CSRF](chapters/18-authorization-roles-cors-and-csrf.md) | Complete |
| 19 | [Testing Java services and web APIs](chapters/19-testing-java-services-and-web-apis.md) | Complete |
| 20 | [API documentation and versioning](chapters/20-api-documentation-and-versioning.md) | Complete |
| 21 | [Calling other APIs, timeouts, and retries](chapters/21-calling-other-apis-timeouts-and-retries.md) | Complete |
| 22 | [File uploads and static resources](chapters/22-file-uploads-and-static-resources.md) | Complete |
| 23 | [Scheduled tasks and background jobs](chapters/23-scheduled-tasks-and-background-jobs.md) | Complete |
| 24 | [Logging, Actuator, health, and observability](chapters/24-logging-actuator-health-and-observability.md) | Complete |
| 25 | [Build JARs, Docker, and deployment](chapters/25-build-jars-docker-and-deployment.md) | Complete |
| 26 | [Capstone: build a complete REST API](chapters/26-capstone-build-a-complete-rest-api.md) | Complete |
| 27 | [Practice exercises, challenges, and solutions](chapters/27-practice-exercises-challenges-and-solutions.md) | Complete |
| 28 | [Glossary, troubleshooting, and next steps](chapters/28-glossary-troubleshooting-and-next-steps.md) | Complete |

## Learning outcomes

By the end of the course, you should be able to generate and run a Spring Boot project; explain how beans and dependency injection work; design HTTP endpoints and DTOs; validate input and return consistent errors; implement service and repository layers; persist data safely with migrations and transactions; add authentication and authorization; test important behavior; document and monitor an API; and package and deploy a small application.

## Capstone project

The course builds toward a reading-list API. The finished application should let clients create, view, search, update, and delete books; validate input; persist records in a relational database; return consistent errors; protect write operations; include automated tests and API documentation; and expose a safe health check. [Chapter 26](chapters/26-capstone-build-a-complete-rest-api.md) provides the implementation plan and final verification checklist.

## How examples and exercises work

Examples are learning starting points, not drop-in production recipes. Run them in a small project that uses a compatible Java and Spring Boot version, then change one thing and observe the result. Some examples omit surrounding imports or project setup when a chapter focuses on one concept; the chapter explains assumptions where they matter.

Each chapter includes practice questions or a challenge followed by an answer or worked solution. Try the task first, then compare your reasoning with the answer. If your solution differs, check whether it meets the same behavior and safety requirements rather than copying the sample mechanically. Use the troubleshooting chapter to investigate unexpected results.

## Suggested project verification loop

From the project root, use the Maven Wrapper included in your generated project:

```bash
./mvnw test
./mvnw package
```

On Windows PowerShell, invoke `mvnw.cmd` from the project root. A successful test run checks the tests that exist; it does not prove every behavior is covered. Before sharing or deploying an application, also review configuration, database migrations, authentication and authorization rules, logs, and secret handling. Check the official documentation for the exact Java and Spring Boot versions your project uses.

## A sensible path through the material

Study Chapters 00–05 to understand Java/build and Spring foundations. Chapters 06–11 develop the HTTP API and application layers. Chapters 12–16 add persistence and database change management. Chapters 17–18 cover security; Chapters 19–24 cover verification, integration, and operations; Chapter 25 introduces packaging and deployment. Finish with the capstone, practice set, and glossary/troubleshooting reference. Return to individual chapters whenever a project task calls for them.

The course is complete as a set of study notes, but learning continues through building and reviewing projects. Framework behavior, security guidance, and supported versions can change; use official documentation when selecting versions or making production decisions.

## Safety and good practice

Never commit passwords, API keys, private certificates, or real user data. Do not expose management endpoints publicly without access controls. Use database constraints in addition to application validation. Treat external network calls and uploaded files as untrusted inputs. Examples are teaching material: review configuration and security requirements before using code in production.

## License

These notes are shared under the MIT License. See [LICENSE](LICENSE).
