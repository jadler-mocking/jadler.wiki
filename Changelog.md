## 1.0.0
* first stable version
* http mocking (verification) implemented
* methods for matching a request by its path renamed from `havingURI` (`havingURIEqualTo`) to more accurate `havingPath` (`havingPathEqualTo`): https://github.com/jadler-mocking/jadler/blob/master/jadler-core/src/main/java/net/jadler/RequestMatching.java#L80
* the method for setting a stub response delay renamed from `withTimeout` to more accurate `withDelay`: https://github.com/jadler-mocking/jadler/blob/master/jadler-core/src/main/java/net/jadler/RequestMatching.java#L80

## 0.9.5
* first public version
* http stubbing implemented