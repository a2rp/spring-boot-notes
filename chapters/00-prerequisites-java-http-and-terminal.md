# 00. Java, HTTP, and Terminal Basics

## Goal

Spring Boot is a Java framework, so a little Java and web vocabulary makes the later chapters easier. You do not need to be an expert before starting.

## Java building blocks

A class describes a kind of object. A method performs an action. A variable stores a value. A record is a concise way to define data that should not change.

~~~java
record Book(long id, String title) {}

class BookShelf {
    String label(Book book) {
        return book.title() + " (#" + book.id() + ")";
    }
}
~~~

The method takes a Book and returns text. Java types help the compiler catch mistakes, such as passing a number where a Book is expected.

## Terminal and HTTP

A terminal runs commands in the project folder. The commands in this course use the Maven Wrapper: on Windows run mvnw.cmd; on macOS or Linux use ./mvnw. HTTP is the request-and-response language used by browsers and APIs. A request has a method, path, headers, and sometimes a body. GET reads; POST usually creates; PUT replaces; PATCH changes part; DELETE removes.

Example: GET /api/books/4 asks for book 4. A JSON response could be {"id":4,"title":"Dune"} with status 200. Status 404 means the requested resource was not found.

## Practice

1. In the BookShelf example, identify the class and method.
2. Which HTTP method normally reads a resource?
3. What is a JSON object with id and title useful for?

### Answers

1. BookShelf is the class; label is the method.
2. GET.
3. It can represent a book response from an API.

## Challenge: describe a request

Write an example request for creating a book. Answer: POST /api/books with Content-Type: application/json and a body such as {"title":"Dune"}. A successful API often replies 201 Created and includes the new resource URL.

## Remember

Know basic Java classes and methods, use a terminal from the project directory, and think of HTTP as a request followed by a response. You can learn deeper details as the course progresses.
