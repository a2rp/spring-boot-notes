# 00. Java, HTTP, and Terminal Basics

## Learning goals

This course builds Spring Boot applications in Java. You do not need to be an expert before beginning, but understanding a few Java, terminal, and web concepts will make the examples easier to follow. By the end of this chapter, you should be able to read a small Java class, run a command from a project folder, and explain the parts of an HTTP request and response.

## Java: classes, objects, fields, and methods

A class is a definition for a kind of object. An object is one concrete value made from that definition. A field stores data on an object. A constructor prepares a new object. A method performs work and may return a value.

~~~java
class Book {
    private final String title;

    Book(String title) {
        this.title = title;
    }

    String title() {
        return title;
    }
}

class Shelf {
    String label(Book book) {
        return "Reading: " + book.title();
    }
}
~~~

Here, `Book` and `Shelf` are classes. `title` is a field. `Book(String title)` is the constructor. `label` is a method that accepts a `Book` and returns a `String`. The `private` keyword prevents other classes from changing the field directly. `final` means the field is assigned once and then kept unchanged.

Java is statically typed: variables and method parameters have declared types. A `String` is text, `int` is a whole number, `boolean` is true or false, and `List<Book>` is an ordered group of books. The compiler can catch a mismatch before the application starts.

~~~java
List<String> names = List.of("Mina", "Raj", "Lee");
for (String name : names) {
    if (name.length() >= 4) {
        System.out.println(name);
    }
}
~~~

This prints Mina and Raj. The loop processes each value, and the `if` statement only runs its block when the condition is true. Spring application code uses the same classes, methods, lists, and conditions.

### Records for simple data

A record is a concise Java type for data that should not change after creation. Java generates a constructor and accessor methods for its components:

~~~java
record BookSummary(long id, String title) {}

BookSummary summary = new BookSummary(12, "Dune");
System.out.println(summary.title());
~~~

Records are useful for request and response data. They are not a replacement for every class: use a normal class when you need mutable state, inheritance, or a more involved lifecycle.

## The terminal and the project directory

A terminal runs commands. The project root is the folder containing project files such as `pom.xml` and the Maven wrapper (`mvnw` or `mvnw.cmd`). Build commands must run from this folder so Maven can find the project configuration.

~~~powershell
cd D:\projects\my-library
Get-ChildItem
.\mvnw.cmd test
~~~

~~~sh
cd ~/projects/my-library
ls
./mvnw test
~~~

Use `mvnw.cmd` in Windows PowerShell and `./mvnw` in macOS or Linux terminals. The wrapper downloads and uses the Maven distribution selected by the project, so the same project can build consistently on different computers. If the terminal says `pom.xml` cannot be found, check your current folder before changing the build configuration.

## HTTP: clients ask, servers answer

HTTP is the request-and-response protocol used by browsers and APIs. A client might be a browser, a mobile app, another server, or a command-line tool. A request contains a method, a path, headers, and sometimes a body. The server replies with a status code, headers, and sometimes a body.

For example, `GET /api/books/12` asks the server to return book 12. The response might have status `200 OK`, a `Content-Type: application/json` header, and this body:

~~~json
{
  "id": 12,
  "title": "Dune"
}
~~~

JSON is text organized into objects and arrays. Object keys and string values use double quotes. Numbers and booleans are not quoted. A request that creates a book might use `POST /api/books`, specify `Content-Type: application/json`, and send `{"title":"Dune"}` as its body.

Common HTTP methods:

- `GET` reads a resource and should not change it.
- `POST` commonly creates a resource or starts an operation.
- `PUT` replaces a resource representation.
- `PATCH` changes part of a resource.
- `DELETE` removes a resource.

Common status codes:

- `200 OK`: the request succeeded and usually has a response body.
- `201 Created`: a resource was created; the response may include its URL in a `Location` header.
- `204 No Content`: the operation succeeded and has no response body.
- `400 Bad Request`: the input is missing or invalid.
- `401 Unauthorized`: authentication is missing or invalid.
- `403 Forbidden`: the caller is authenticated but lacks permission.
- `404 Not Found`: the requested resource does not exist.
- `500 Internal Server Error`: an unexpected server failure occurred.

## Try a local request

When a later chapter starts a local application, use curl to inspect its response:

~~~sh
curl -i http://localhost:8080/api/books/12
~~~

The `-i` option prints status and headers. `localhost` means your own computer. Port 8080 is a common default, but the application can be configured to use another port. A server usually keeps running in its terminal; press Ctrl+C there to stop it.

## Exercises

1. In the first Java example, name the classes, field, constructor, and method.
2. What is the difference between `GET /api/books/12` and `POST /api/books`?
3. Which status is most suitable when a book was successfully created?
4. The build says it cannot find `pom.xml`. What should you check first?
5. What does `Content-Type: application/json` tell the server?
6. A client is signed in but not allowed to delete a book. Is 401 or 403 more appropriate?

### Exercise answers

1. The classes are `Book` and `Shelf`; `title` is the field; `Book(String title)` is the constructor; `label` is the method.
2. GET reads one existing resource. POST sends data to create a resource in the collection.
3. `201 Created`, often with a Location header identifying the new resource.
4. Confirm the terminal is in the project root containing `pom.xml`.
5. It tells the server how to interpret the request body: as JSON.
6. 403, because the caller is known but does not have permission.

## Challenge: write and explain a create request

Write an HTTP request that creates a book titled Dune. Then describe a successful response and an invalid-input response.

### Challenge answer

~~~http
POST /api/books HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"title":"Dune"}
~~~

If the title passes validation and the book is saved, return `201 Created`, a Location header such as `/api/books/42`, and optionally the created book as JSON. If the title is blank, return `400 Bad Request` with a safe, readable validation message. Do not return a stack trace to the client.

## Key takeaways

- Classes define objects; fields store data; methods perform work.
- The Maven wrapper builds a project when run from its root directory.
- HTTP requests contain a method and path, and may also contain headers and a body.
- Status codes and JSON responses let clients understand what happened.
- These basics are enough to start; later chapters explain the Spring-specific pieces.

## References

- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/); [Spring MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html); [Spring REST service guide](https://spring.io/guides/gs/rest-service)
