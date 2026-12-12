# 19. Testing Java Services and Web APIs

## Learning goals

Tests give you a repeatable way to check behavior after a change. This chapter distinguishes plain unit tests, Spring web-slice tests, and integration tests. It shows what to test at each level and how to avoid tests that only repeat implementation details.

## Unit tests: fast checks of Java behavior

A unit test constructs a class and checks its behavior without starting the full Spring context. It is ideal for calculations, input normalization, and business rules.

~~~java
class DiscountServiceTest {
    @Test
    void appliesTenPercentDiscount() {
        DiscountService service = new DiscountService();
        BigDecimal result = service.discount(new BigDecimal("10.00"), 10);
        assertEquals(new BigDecimal("9.00"), result);
    }
}
~~~

This test is deterministic: it does not use a database, clock, network, or real credentials. If a service needs a repository, pass a fake or mock dependency. Test what the service returns or what effect it requests from the dependency.

## Web-slice tests: check HTTP behavior

A web test verifies routing, JSON conversion, validation, status codes, and headers without loading every part of the application. In Spring MVC projects, `@WebMvcTest` with MockMvc is a common approach. Mock the service collaborator so the test focuses on the controller boundary.

~~~java
@WebMvcTest(BookController.class)
class BookControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean BookService books;

    @Test
    void returnsBookAsJson() throws Exception {
        given(books.findOne(7L)).willReturn(new BookResponse(7L, "Dune"));

        mvc.perform(get("/api/books/7"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(7))
            .andExpect(jsonPath("$.title").value("Dune"));
    }
}
~~~

Annotation names for mock beans can vary by Spring Boot/Spring Framework release; use the test annotation recommended by your version. The important idea is to isolate the web layer and assert what an HTTP client observes.

## Integration tests: verify components together

An integration test loads more application configuration and checks whether components cooperate. Use it for repository queries, transaction behavior, migrations, and security wiring. Point it at an isolated test database; never run tests against production data. A containerized database can provide realistic behavior when compatibility matters.

Integration tests are slower, so keep a balanced suite: many small unit tests, focused web tests, and fewer integration tests for critical wiring and persistence.

## Test behavior, not private details

Good tests describe behavior: `blankTitleReturnsBadRequest`, `unknownBookReturnsNotFound`, or `duplicateIsbnIsRejected`. Assert status, response fields, and important headers. Avoid asserting the exact number of internal helper calls unless that interaction is itself the contract. Over-mocking can make a test pass even when the whole feature is broken.

For validation, test boundaries: a title of length 120 should pass if the maximum is 120; length 121 should fail. For authorization, test anonymous, reader, and editor identities. For pagination, test zero, max size, and over-limit size. Tests should not depend on execution order or current wall-clock time; inject a fixed Clock where time matters.

## Run tests with Maven Wrapper

~~~powershell
.\mvnw.cmd test
~~~

~~~sh
./mvnw test
~~~

To run one test class, use Maven's test selector, for example `./mvnw -Dtest=BookControllerTest test`. Fix the first meaningful failure, not just the final “build failed” line. A failing test often reveals a useful mismatch between the expected contract and current behavior.

## Exercises

1. Which test type is best for a pure discount calculation?
2. Which test type checks JSON serialization and route mapping without loading the full app?
3. Why must integration tests use an isolated database?
4. What are two useful assertions for a successful POST?
5. Why test both boundary-valid and just-outside-boundary values?

### Answers

1. A plain unit test.
2. A web-slice test such as `@WebMvcTest` with MockMvc.
3. Tests may create, update, or delete data; production records must never be at risk.
4. Assert 201 Created, the response body, and/or a Location header for the new resource.
5. Boundary tests catch off-by-one errors and confirm the intended rule precisely.

## Challenge: test book creation end to end at the web boundary

Write a test for `POST /api/books` that checks success and invalid input. State which dependencies are real and which are mocked.

### Challenge answer

Use a web-slice test for BookController. Mock BookService to return a BookResponse for a valid request. Send JSON with a title and author; assert 201, the JSON fields, and the Location header. Then send a blank title; assert 400 and the stable validation error code/field name. The MVC test infrastructure and JSON converter are real; the application service is mocked. Add a separate integration test to verify that the real service and repository persist a valid book.

## Key takeaways

- Unit, web-slice, and integration tests answer different questions.
- Test the behavior a caller observes: values, statuses, headers, and data effects.
- Isolate tests from production resources and nondeterministic time.
- Add boundary cases and security cases, not only happy paths.
- Run the wrapper test command before each push.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring Boot testing](https://docs.spring.io/spring-boot/reference/testing/); [JUnit 5 user guide](https://junit.org/junit5/docs/current/user-guide/)
