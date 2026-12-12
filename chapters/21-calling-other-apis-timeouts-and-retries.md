# 21. Calling Other APIs, Timeouts, and Retries

## Treat the network as unreliable

An external service can be slow, unavailable, or return an error. Configure connection and response timeouts so a request cannot wait forever. Put the HTTP client in a service or adapter, not directly in a controller.

~~~java
// Conceptual service boundary; configure a supported Spring HTTP client
// and its timeout settings for the Boot version in your project.
interface CurrencyRates {
    Rate currentRate(String currencyCode);
}
~~~

Keep external response formats behind an adapter so the rest of your application uses its own types. Retry only failures that may be temporary and only when repeating the operation is safe. Retrying a read is often safer than retrying a payment creation. Use an idempotency key or deduplication when a write might be repeated.

A timeout limits how long you wait; a retry increases load. Add a small bounded retry policy with backoff, and use a circuit breaker only when it helps contain repeated failures.

## Exercises and answers

1. Why configure timeouts? Answer: to bound waiting and release resources when a dependency stalls.
2. Should every error be retried? Answer: no; validation errors and most client errors will not improve on retry.
3. Why can retrying a payment be dangerous? Answer: the first request may have succeeded even if its response was lost, so the retry can charge twice.

## Challenge: design a safe read

Fetch a weather reading with one retry on transient server errors. Answer: set finite connect/read timeouts, retry only selected transient failures once with backoff, and return a controlled unavailable response if the dependency remains down. Do not leak credentials or raw upstream bodies.
