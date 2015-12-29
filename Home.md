[![Build Status](https://api.travis-ci.org/jadler-mocking/jadler.png)](https://travis-ci.org/jadler-mocking/jadler)

Welcome to Jadler, Java http mocking library.

If you need a simple way to create a stub http server in your integration tests and do some http communication mocking, look no further! Writing tests for http client applications can be as easy as:

```java
@Test
public void getAccount() {

    onRequest()
        .havingMethodEqualTo("GET")
        .havingPathEqualTo("/accounts/1")
        .havingBody(isEmptyOrNullString())
        .havingHeaderEqualTo("Accept", "application/json")
    .respond()
        .withDelay(2, SECONDS)
        .withStatus(200)
        .withBody("{\\"account\\":{\\"id\\" : 1}}")
        .withEncoding(Charset.forName("UTF-8"))
        .withContentType("application/json; charset=UTF-8");

    final AccountService service = new AccountServiceRestImpl("http", "localhost", port());
    final Account account = service.getAccount(1);
       
    assertThat(account, is(notNullValue()));
    assertThat(account.getId(), is(1));
}


@Test
public void deleteAccount() {

    onRequest()
        .havingMethodEqualTo("DELETE")
        .havingPathEqualTo("/accounts/1")
    .respond()
        .withStatus(204);

    final AccountService service = new AccountServiceRestImpl("http", "localhost", port());
    service.deleteAccount(1);
     
    verifyThatRequest()
        .havingMethodEqualTo("DELETE")
        .havingPathEqualTo("/accounts/1")
    .receivedOnce();
}

@Test
public void getFile() throws IOException{
    initJadlerListeningOn(8081).that().respondsWithDefaultStatus(200);
    String fileService = "http://localhost:8081/getExcelFile";

    byte[] bytes = IOUtils.toByteArray(new FileInputStream(myExcelFile));
        
    onRequest()
        .havingPathEqualTo("/getExcelFile")
    .respond()
        .withBody(bytes)
	.withContentType("application/vnd.ms-excel")
	.withHeader("Content-Length", Integer.toString(bytes.length));
	     
    HttpClient client = new HttpClient(new MultiThreadedHttpConnectionManager());
    GetMethod get = new GetMethod(new URL(fileService).toExternalForm());
    int responseCode = client.executeMethod(get);
	     
    assertEquals(200, responseCode);
    assertEquals(bytes.length, get.getResponseBodyAsString().getBytes().length);
}
```

* [Jadler Usage Tutorial](http://jadler-mocking.github.com/jadler/net/jadler/Jadler.html) (embedded to the `net.jadler.Jadler` class)
* [Complete Documentation](http://jadler-mocking.github.com/jadler/)

# What's new
* don't forget to follow Jadler on Twitter to learn easily about new releases and features: [@JadlerMocker](https://twitter.com/JadlerMocker)
* [Changelog](https://github.com/jadler-mocking/jadler/blob/master/RELEASENOTES.md)

## 2015-12-29
New version 1.2.0 is now available. Thanks to [lukas-krecan](https://github.com/lukas-krecan) for the contribution! [Read more about the release](https://github.com/jadler-mocking/jadler/wiki/What's-new-in-1.2.0).

## 2015-10-05
New minor version 1.1.2 is now available. Thanks to [lukas-krecan](https://github.com/lukas-krecan) and [rosell](https://github.com/rosell) for their contribution and bug reports! [Read more about the release](https://github.com/jadler-mocking/jadler/wiki/What's-new-in-1.1.2).

## 2014-06-07
New minor version 1.1.1 is now available thanks to a contribution from [christiangalsterer](https://github.com/christiangalsterer)!

## 2013-11-02
Jadler 1.1.0 is out! Special thanks to [benky](https://github.com/Benky) and [lukas-krecan](https://github.com/lukas-krecan) for their contributions and reviews!

## 2013-07-01
Jadler 1.0.0 released! The first stable version is finally out! Special thanks to [benky](https://github.com/Benky), [liry](https://github.com/liry) and [lukas-krecan](https://github.com/lukas-krecan) for their contributions and reviews!

## 2013-03-18
Jadler 0.9.5 released! Special thanks to [benky](https://github.com/Benky), [liry](https://github.com/liry) and [jumarko](https://github.com/jumarko) for their contributions!


# Adding Jadler
To add Jadler to your Java project just put the following dependency to the Maven ```pom.xml``` file:

```xml
<dependency>
    <groupId>net.jadler</groupId>
    <artifactId>jadler-all</artifactId>
    <version>1.2.0</version>
    <scope>test</scope>
</dependency>
```

* [More on Adding Jadler](https://github.com/jadler-mocking/jadler/wiki/Adding-Jadler)