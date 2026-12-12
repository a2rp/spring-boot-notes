# 05. Configuration Properties and Profiles

## Keep changing values outside Java

A port, page size, or external URL can differ between your laptop and production. Put safe defaults in src/main/resources/application.properties:

~~~properties
server.port=8080
app.library.page-size=20
app.library.name=Reading Room
~~~

Override a setting with an environment variable such as SERVER_PORT=8091. Environment configuration lets the same built application run in several places.

## Bind a group of settings

~~~java
@ConfigurationProperties(prefix = "app.library")
public record LibrarySettings(int pageSize, String name) {}
~~~

Enable discovery with @ConfigurationPropertiesScan on the application class. The property app.library.page-size binds to pageSize. For groups of settings this is easier to maintain than many scattered @Value annotations.

Profiles load environment-specific values. For example application-dev.properties can enable useful local logging, while production values come from protected environment variables. Activate a profile with SPRING_PROFILES_ACTIVE=dev. A profile is configuration, not a separate codebase.

Never commit real passwords, tokens, or private keys. If a secret is pushed, rotate it; deleting it from the latest file does not remove it from Git history.

## Exercises and answers

1. What is the default port in this example? Answer: 8080.
2. How can an environment override it? Answer: set SERVER_PORT=8091.
3. Where should a database password live? Answer: in a protected environment or secret manager, not a committed file.

## Challenge: choose a page size

Set the default to 20 and use 50 on your development machine. Answer: keep app.library.page-size=20 in application.properties and set APP_LIBRARY_PAGE_SIZE=50 in the environment. Confirm the value with a startup log or configuration-backed endpoint, then remove any diagnostic endpoint.
