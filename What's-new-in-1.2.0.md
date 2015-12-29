### An alternative implementation of the stub server
Jadler now contains an alternative implementation of the [StubHttpServer](https://github.com/jadler-mocking/jadler/blob/bf805bc844c820992bb2de0cb99ab5a3364d0ca2/jadler-core/src/main/java/net/jadler/stubbing/server/StubHttpServer.java) interface which can be used instead of the default Jetty based implementation. To learn to use it please read [Using the Alternative Stub Server Implementation](https://github.com/jadler-mocking/jadler/wiki/Using-the-Alternative-Stub-Server-Implementation).

### The Date Header 
The Jetty implementation of the stub server now sends the `Date` header automatically in every stub response as required in `RFC 2616`.