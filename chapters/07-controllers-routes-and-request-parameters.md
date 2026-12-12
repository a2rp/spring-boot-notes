# 07. Controllers, Routes, and Request Parameters

## Map URLs to methods

A controller is the web boundary of an application. It reads path values, query parameters, headers, and request bodies, then delegates work to a service. Keep business rules out of controller methods.

~~~java
@RestController
@RequestMapping("/api/books")
class BookController {
    @GetMapping("/{id}")
    BookView find(@PathVariable long id) {
        return service.findById(id);
    }

    @GetMapping
    List<BookView> list(@RequestParam(defaultValue = "0") int page) {
        return service.list(page);
    }
}
~~~

The first mapping handles GET /api/books/12; the second handles GET /api/books?page=0. Spring converts simple path and query values to Java types. Invalid conversions should produce a client error rather than being silently accepted.

Use a response DTO such as BookView rather than returning a database entity. A controller should also choose appropriate HTTP statuses. For create operations, ResponseEntity.created(location).body(view) can return 201 and a Location header.

## Exercises and answers

1. Which annotation reads a path segment? Answer: @PathVariable.
2. Which annotation reads ?page=2? Answer: @RequestParam.
3. Where should the rule "a title cannot be duplicated" live? Answer: in the service, supported by a repository query.

## Challenge: add search

Support GET /api/books?title=java. Answer: accept @RequestParam(required=false) String title and delegate to a service search method. If the value is absent, return the default list; do not put database query code in the controller.
