# 24. Logging, Actuator, Health, and Observability

## Learning goals

When an application runs outside your laptop, you need evidence to understand its behavior. This chapter distinguishes logs, metrics, and traces; introduces Spring Boot Actuator; explains safe health checks; and shows what must not be exposed or recorded.

## Logs: records of individual events

Logs describe events such as application startup, a rejected request, or a completed job. Use a logging framework rather than `System.out.println` in application code:

~~~java
private static final Logger log = LoggerFactory.getLogger(BookService.class);

void recordCreated(Book book) {
    log.info("Book created id={} titleLength={}",
        book.getId(), book.getTitle().length());
}
~~~

Parameterized logging avoids building a string when the level is disabled. Use levels consistently: DEBUG for detailed development information, INFO for meaningful lifecycle or business milestones, WARN for handled unusual conditions, and ERROR for failures requiring attention. Never log passwords, access tokens, authorization headers, full payment data, or unnecessary personal information.

Add a request/correlation ID so a set of events from one request can be found together. If a client supplies an ID, validate its length and allowed characters before trusting it; otherwise generate one at the edge. Avoid logging entire request bodies by default.

## Metrics: numbers over time

Metrics answer questions such as “How many requests failed?” or “How long did this endpoint take?” Useful measurements include request rate, error rate, latency, queue depth, and database pool use. Use bounded labels such as route template and status category. Do not label metrics with arbitrary user IDs, request IDs, or book titles; unbounded label values create high cardinality and can overwhelm a metrics system.

## Traces: follow a request across services

A trace links timed spans from a request as it travels through your application and downstream services. Traces help locate which dependency is slow. Propagate trace context through supported instrumentation, and avoid putting sensitive information in span attributes.

Logs, metrics, and traces complement one another. A metric can show that latency rose; a trace can locate the slow call; logs can explain the specific failure.

## Actuator and health endpoints

Spring Boot Actuator provides operational endpoints when the dependency is included. Expose only the endpoints required by operators. A minimal web exposure might be configured as:

~~~properties
management.endpoints.web.exposure.include=health,info
~~~

This setting does not replace authentication or network controls. Keep management endpoints private or protected. Do not expose environment, configuration, heap, or shutdown capabilities publicly without a reviewed need and strong controls. Endpoint names and defaults can change; consult the Actuator reference for your Boot version.

Health should answer whether an instance is ready to serve traffic. A liveness check should not fail merely because a temporary downstream system is unavailable; a readiness check may account for dependencies needed to serve requests. Misconfigured health checks can cause a platform to restart every instance during a dependency outage, making recovery worse.

## Exercises

1. What is the difference between a log and a metric?
2. Why should a user ID not be a metric label?
3. Should a health endpoint reveal database credentials?
4. What does a trace help you understand?
5. Why distinguish readiness from liveness?

### Answers

1. A log records an individual event; a metric is a numeric measurement summarized over time.
2. User IDs have unbounded values, creating high-cardinality metrics and potentially exposing private data.
3. No. Health responses must not expose secrets or internal configuration.
4. The path and timing of work across components and downstream calls.
5. Liveness asks whether the process should keep running; readiness asks whether it should receive traffic. They have different operational consequences.

## Challenge: investigate a slow API

A books endpoint becomes slow after deployment. Plan a safe investigation using logs, metrics, and traces.

### Challenge answer

First check request latency and error-rate metrics by bounded route template and status. Compare before and after deployment. Use a trace to identify whether time is spent in application code, SQL, or an external call. Search correlated logs for the request ID and safe failure context. Inspect query plans or connection-pool metrics if the database is implicated. Do not enable verbose logging indefinitely or expose management endpoints publicly. After a fix, compare the same measurements and remove temporary diagnostics.

## Key takeaways

- Logs record events; metrics reveal trends; traces follow work across boundaries.
- Use correlation IDs and structured, non-sensitive log fields.
- Keep metric labels bounded and avoid personal identifiers.
- Expose only necessary Actuator endpoints and protect management access.
- Design health checks to support recovery rather than amplify outages.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot getting started](https://spring.io/projects/spring-boot)
