Welcome to Jadler, Java http mocking library.

If you need a simple way to create a stub http server in your integration tests, look no further!

```java
@Test
public void testPostMethod() {

    onRequest()
        .havingMethodEqualTo("POST")
        .havingURIEqualTo("/projects")
        .havingBody(not(isEmptyOrNullString()))
        .havingHeaderEqualTo("Content-Type", "application/json")
    .respond()
        .withTimeout(2, SECONDS)
        .withStatus(201)
        .withBody("{\\"project\\":{\\"id\\" : 1}}")
        .withEncoding(Charset.forName("UTF-8"))
        .withContentType("application/json; charset=UTF-8")
        .withHeader("Location", "/projects/1");
```

* [Jadler Usage Tutorial](http://jadler-mocking.github.com/jadler/net/jadler/Jadler.html)
* [Complete Documentation](http://jadler-mocking.github.com/jadler/)
* 