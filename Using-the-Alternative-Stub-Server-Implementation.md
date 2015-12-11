A stub http server is a necessary Jadler component which accepts all incoming http requests during the integration test execution and produces stub http responses. This component is pluggable (and therefore interchangeable), the implementation requires to implement the [StubHttpServer](link) interface and stick to the contract described in it.

Jadler provides a standard implementation of the stub server built using the Jetty http server. Although it's the standard and recommended way to use Jadler, there may be special circumstances when the Jetty library may cause troubles. More specifically, in some specific setup you may encounter version clashes of the servlet implementations (the implementation used by Jetty vs an implementation used in the tested application).

If you encounter such a problem you can use an alternative implementation of the stub http server provided by Jadler. This implementation uses a rather non-standard [com.sun.net.httpserver](http://blogs.operationaldynamics.com/andrew/software/free-java/sun-secret-webserver) package. Even though it's not a standart part of a JRE it seems to be available on both Oracle and OpenJDK implementations.

