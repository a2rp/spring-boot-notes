# 00. Java, HTTP, and Terminal Basics

## What you will learn

Spring Boot is a Java framework. Before building a web application, it helps to know what a Java class and method are, how to run a command in a project folder, and how a browser or API client exchanges data with a server. You do not need advanced Java, networking, or command-line experience yet. This chapter introduces only the pieces used in the course.

## Java classes, objects, and methods

A class defines a kind of object. An object is one value created from that class. A method is an operation the class can perform. Java types describe what values a method expects and returns, which lets the compiler detect many mistakes before the program runs.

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

class GreetingExample {
    String greeting(Book book) {
        return "Now reading: " + book.title();
    }
}
~~~

`Book` is a class. `book` is a variable referring to a particular Book object. `title()` and `greeting(...)` are methods. The method `greeting` needs a Book and returns a String. The `private` field prevents other classes from changing the title directly; the constructor sets it when the object is made.

Modern Java also has records for small immutable data carriers:

~~~java
record BookView(long id, String title) {}

BookView view = new BookView(7, "Dune");
System.out.println(view.title());
~~~

The record generates a constructor and accessor methods. Spring can later convert records to JSON responses. Use ordinary classes when an object has behavior or mutable state; use records for simple data values.

## Collections and simple decisions

A List holds an ordered group of values. An `if` statement chooses what to do based on a condition.

~~~java
List<String> titles = List.of("Dune", "Kindred", "Beloved");
for (String title : titles) {
    if (title.length() > 5) {
        System.out.println(title);
    }
}
~~~

This prints `Kindred` and `Beloved`. Java uses braces to mark blocks, and statements usually end with semicolons. You will see these same classes, methods, lists, and conditions inside Spring services.

## What is HTTP?

HTTP is a request-and-response protocol. A client (browser, mobile app, or command-line tool) sends a request to a server. A request has a method, a path, headers, and sometimes a body. The server replies with a status code, headers, and sometimes a body.

For example, a request to `GET /api/books/7` asks for book 7. A response could be status `200 OK` and this JSON body:

~~~json
{
  "id": 7,
  "title": "Dune"
}
~~~

JSON is a text format for structured data. Object fields have names and values. A JSON string needs double quotes; numbers are not quoted. A request that creates a book might use `POST /api/books`, a `Content-Type: application/json` header, and a body such as `{"title":"Dune"}`.

Common methods:

- `GET` reads data.
- `POST` creates a resource or asks the server to perform an operation.
- `PUT` replaces a resource.
- `PATCH` changes part of a resource.
- `DELETE` removes a resource.

Common responses include `200 OK` (request succeeded), `201 Created` (a resource was created), `204 No Content` (succeeded without a body), `400 Bad Request` (the input is invalid), `401 Unauthorized` (authentication is missing or invalid), `403 Forbidden` (the user is known but not allowed), and `404 Not Found` (the resource does not exist).

## Your terminal and project folder

A terminal runs commands. Before running a build command, move into the project root—the folder containing `pom.xml` and `mvnw.cmd` or `mvnw`. The Maven Wrapper uses the Maven version configured for that project.

~~~powershell
cd path\to\my-library
dir
.\mvnw.cmd test
~~~

~~~sh
cd path/to/my-library
ls
./mvnw test
~~~

If the command says the wrapper cannot be found, you are likely in the wrong folder. On Windows, use `mvnw.cmd`; on macOS or Linux, use `./mvnw`. A running web server usually stays attached to the terminal; press `Ctrl+C` to stop it.

## Try an HTTP request

After a later chapter starts your application, ask a local endpoint for a response:

~~~sh
curl -i http://localhost:8080/api/books/7
~~~

The `-i` option displays the status and response headers as well as the body. `localhost` means your own computer. Port `8080` is a common default, but the application can use a different port.

## Exercises

1. In the Book example, identify the class, field, constructor, and method.
2. What is the difference between `GET /api/books/7` and `POST /api/books`?
3. Which status best represents a successfully created book?
4. The terminal says `pom.xml` cannot be found. What should you check?
5. What does the `Content-Type: application/json` request header describe?

### Answers

1. `Book` is the class; `title` is its field; `Book(String title)` is the constructor; `title()` is a method.
2. GET asks to read the book with id 7. POST sends data to create a book in the collection.
3. `201 Created`; a useful API also returns a Location header pointing to the new book.
4. Check that the terminal is in the project root, the folder containing `pom.xml`.
5. It tells the server that the request body is JSON, so it can decode the body correctly.

## Challenge: design and explain a create request

Write down an HTTP request for a client creating a book titled `Dune`, then explain the response you expect.

### Challenge answer

~~~http
POST /api/books HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"title":"Dune"}
~~~

The server should validate the title, store the book, and reply with `201 Created`. The response may include a `Location: /api/books/42` header and a JSON representation containing the generated id. If the title is blank, a well-designed API should return `400 Bad Request` with a readable validation error.

## Key takeaways

- Classes describe objects; methods perform work; types describe expected values.
- HTTP is a structured request followed by a response.
- JSON carries structured values, and status codes tell clients what happened.
- Run Maven Wrapper commands from the project root.
- These foundations are enough to begin building Spring Boot examples; the course will explain each new Java and web idea as it appears.
