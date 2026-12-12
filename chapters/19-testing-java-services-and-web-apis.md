# 19. Testing Java Services and Web APIs

## Test behavior at the right level

A unit test checks one Java class quickly. A web slice test checks routing, JSON conversion, and validation without starting every infrastructure component. An integration test starts a broader application context and may use a test database.

~~~java
class PriceServiceTest {
    @Test
    void appliesDiscount() {
        PriceService service = new PriceService();
        assertEquals(new BigDecimal("9.00"),
            service.discount(new BigDecimal("10.00"), 10));
    }
}
~~~

For a controller, Spring's MockMvc can issue requests without opening a network port. Check the status, JSON fields, and important headers. For repositories, use a test database compatible with the query behavior you rely on.

A useful test name describes behavior: blankTitleReturnsBadRequest. Prefer testing observable outcomes over private implementation details. Run the full suite with the Maven wrapper before pushing.

## Exercises and answers

1. Which test is fastest: a unit test or full integration test? Answer: usually the unit test.
2. What should an API test assert? Answer: status, response body, and relevant headers.
3. Why test a repository against a real database engine for critical queries? Answer: SQL and database behavior can differ from an in-memory substitute.

## Challenge: test missing books

Write a service or web test for GET /api/books/999. Answer: arrange an empty repository, send the request, assert 404, and verify the response has the expected safe error code. Also test an existing ID returns 200 and the matching DTO.
