# 21. Calling Other APIs, Timeouts, and Retries

## Learning goals

Many applications call another service for shipping rates, payment status, weather, or identity. This chapter shows how to isolate that integration, configure finite timeouts, handle errors, and retry only when repeating a request is safe.

## Put an adapter around the remote service

Do not let controllers construct URLs or parse third-party JSON. Create a small client/service boundary that translates the external API into your application's types. Spring's `RestClient` is a synchronous option in newer Spring versions; `WebClient` supports reactive/non-blocking workflows. Check the client API available in the Spring version selected for your project.

~~~java
record RateResponse(String currency, BigDecimal rate) {}

@Component
class CurrencyRateClient {
    private final RestClient client;

    CurrencyRateClient(RestClient.Builder builder) {
        this.client = builder
            .baseUrl("https://rates.example.test")
            .build();
    }

    RateResponse currentRate(String currency) {
        return client.get()
            .uri("/api/rates/{currency}", currency)
            .retrieve()
            .body(RateResponse.class);
    }
}
~~~

This illustrates a remote read. In a real app, configure the base URL outside Java code, set connection and response timeouts on the underlying request factory, add authentication securely if required, and map remote errors to a safe application-level exception. Do not hard-code tokens or URLs that differ by environment.

## Timeouts protect your application

A connection timeout limits how long the client waits to establish a connection. A response/read timeout limits how long it waits for the remote server to return data. Without finite timeouts, request threads and connections can remain occupied for too long. Pick limits based on the user's latency budget and the dependency's behavior; no single timeout fits every service.

Timeouts do not guarantee that the remote operation failed. The server may have completed a request while the response was lost. This is especially important for POST operations such as payments or orders.

## Retry carefully

Retry only likely transient failures, such as selected connection failures or temporary server errors. Do not retry malformed input or most 4xx responses. Use a bounded retry count and backoff rather than immediate endless loops. Each retry increases load and can make an outage worse.

Read operations are often safer to retry. For a write, use an idempotency key or other deduplication mechanism so the same logical operation is not applied twice. Also consider a circuit breaker when repeated calls to an unhealthy dependency should be stopped temporarily, but add it only with clear metrics and recovery behavior.

## Translate errors and protect data

Log safe metadata such as dependency name, latency, status category, and correlation ID. Do not log authorization headers, API keys, or full sensitive responses. Return an understandable error to the caller without exposing the upstream stack trace or secret details. Decide whether the caller can retry, try later, or use a fallback.

## Exercises

1. Why does an outgoing HTTP client need a timeout?
2. Which failures are poor candidates for retry?
3. Why can a timed-out payment still have succeeded?
4. What prevents a retried create request from duplicating an order?
5. Why isolate remote JSON mapping behind an adapter?

### Answers

1. To bound waiting and release application resources if the dependency stalls.
2. Invalid requests and most permanent client errors such as validation failures.
3. The payment service may have processed it but the response may have been delayed or lost.
4. An idempotency key or server-side deduplication tied to the logical operation.
5. It keeps third-party field names and errors from spreading through the application's domain and controllers.

## Challenge: design a resilient rate lookup

Build a service that looks up a currency rate, limits waiting, retries one transient failure, and returns a controlled error if the dependency remains unavailable. State what you would test.

### Challenge answer

Configure finite connect and response timeouts on the selected HTTP client. Put the call behind a CurrencyRateClient adapter. Retry at most once or twice with a small backoff for selected transient failures only. Map an exhausted failure to a domain exception such as `RateServiceUnavailableException`, then translate it to a safe 503 response if that fits the API contract. Tests should cover a successful response, a non-retryable 4xx, a transient failure followed by success, and repeated failure. Verify credentials are not logged.

## Key takeaways

- Keep remote integration code behind an adapter/service boundary.
- Set finite connection and response timeouts.
- Retry only transient errors with a bounded policy and backoff.
- Protect write operations with idempotency because timeouts do not prove failure.
- Keep remote credentials and sensitive response data out of logs.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html); [Spring REST service guide](https://spring.io/guides/gs/rest-service)
