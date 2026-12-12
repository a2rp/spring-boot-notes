# 24. Logging, Actuator, Health, and Observability

## Make application behavior visible

Logs are timestamped events; metrics are numeric measurements over time; traces follow a request across components. Together they help answer what failed, how often, and where time was spent.

Use structured, useful log messages. Include a request or correlation ID when available. Never log passwords, tokens, private data, or full sensitive request bodies. Choose log levels: ERROR for failures requiring attention, WARN for unusual but handled cases, INFO for lifecycle/business milestones, DEBUG for development detail.

Spring Boot Actuator can expose health and other operational endpoints when the dependency is included. Expose only what operators need and secure management endpoints. A health endpoint should report whether the application can serve traffic; detailed environment or configuration data must not be public.

## Example log

~~~java
logger.info("Created book id={} titleLength={}", book.getId(), book.getTitle().length());
~~~

Log identifiers and safe metadata rather than entire sensitive objects. Metrics should use bounded labels; never use user IDs as metric labels because cardinality can grow without limit.

## Exercises and answers

1. Logs versus metrics? Answer: logs record individual events; metrics summarize numeric measurements over time.
2. Should management endpoints be public by default? Answer: no, restrict and expose intentionally.
3. Should a metric label contain arbitrary request IDs? Answer: no, that creates unbounded cardinality.

## Challenge: investigate a slow endpoint

Answer: correlate request logs, inspect latency metrics by route, check database query timing, and trace downstream calls if available. Record the observation and improve the slow dependency; do not log secrets or enable verbose production logs indefinitely.
