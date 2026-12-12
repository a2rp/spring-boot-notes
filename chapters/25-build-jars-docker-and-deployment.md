# 25. Build JARs, Docker, and Deployment

## Learning goals

This chapter explains how a Spring Boot application is packaged, how runtime configuration differs from source code, how a container image is built, and what to verify before and after deployment. A successful local run is only one step; a deployed service also needs secure configuration, a database plan, health monitoring, and a recovery strategy.

## Package and run the application

Run the test and package goals from the project root:

~~~powershell
.\mvnw.cmd clean test package
~~~

~~~sh
./mvnw clean test package
~~~

The build creates a JAR under `target/`. The exact filename comes from the Maven artifact and version. Run it with:

~~~sh
java -jar target/library-api-0.0.1-SNAPSHOT.jar
~~~

The packaged app includes the embedded server and its runtime dependencies. Keep runtime configuration outside the artifact where possible. For example, use environment variables for the database URL and port so the same JAR can run in test and production environments.

## Containerize the JAR

Docker packages an application and its runtime into an image. A simple multi-stage example separates the build JDK from the runtime JRE:

~~~dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
COPY .mvn .mvn
COPY mvnw pom.xml ./
COPY src src
RUN chmod +x mvnw && ./mvnw -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /workspace/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
~~~

This is a teaching example. Select a Java image compatible with your Spring Boot release. For production, pin a supported image version (and often an immutable digest), scan the resulting image, keep base images updated, and configure a non-root user. Do not copy secrets into an image layer. A Docker build context should exclude local credentials, build outputs, and unnecessary files with `.dockerignore`.

## Configure deployment securely

Supply the database URL, username, password, encryption keys, and external API credentials using the hosting platform's protected settings or secret manager. Do not bake them into the JAR, Dockerfile, or public repository. Set resource limits based on measured use. Ensure logs go to the platform's collection mechanism and avoid writing important state only to the container filesystem.

For a database deployment, apply schema migrations in a controlled order. Back up important data according to the service's recovery plan. Verify that a new application version can work with the schema during a rolling deployment, where old and new versions may run at the same time.

## Deployment checklist

Before deployment: run automated tests, inspect the artifact, scan dependencies and image, verify secrets are external, and review migration SQL. During rollout: check startup, readiness, error rates, and latency. After rollout: call a smoke-test endpoint, confirm key user flows, inspect logs/metrics, and keep a rollback or forward-fix plan. A health check that exposes details publicly is not a monitoring strategy; restrict management access.

## Exercises

1. Where does Maven place a packaged artifact by default?
2. Why should a secret not be copied into a Docker image?
3. What is the benefit of a multi-stage build?
4. Why must a migration be checked before a rolling deployment?
5. Name three things to verify after a release.

### Answers

1. In the `target/` directory.
2. Image layers can be inspected or shared; deleting the secret in a later layer may not remove it from earlier layers.
3. The final image can contain only the runtime and JAR instead of build tools and source files.
4. Old and new application versions may run at the same time and both must work with the schema during rollout.
5. Startup/readiness, smoke-test response, error rate, latency, logs, or critical user flow (any three).

## Challenge: prepare a release checklist

Your reading-list API is ready for a test environment. Write a checklist covering build, configuration, database, security, and verification.

### Challenge answer

1. Run `clean test package` and confirm all tests pass.
2. Build an image with a supported pinned Java base and non-root user.
3. Inject database credentials and API keys from protected settings; confirm none are in the image or logs.
4. Apply reviewed migrations to an isolated test database and verify existing data remains valid.
5. Restrict management endpoints and confirm the intended public routes only.
6. Deploy, wait for readiness, call a smoke-test endpoint, create/read a test book, and inspect error/latency metrics.
7. Document how to roll back or apply a forward fix if checks fail.

## Key takeaways

- Build and test before packaging; the JAR is the deployable application artifact.
- Containers should use a compatible, maintained runtime and avoid running as root.
- Keep secrets and environment-specific configuration outside the image.
- Plan migrations for rolling deployments and important data.
- Verify the release using health, smoke tests, logs, metrics, and a recovery plan.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
