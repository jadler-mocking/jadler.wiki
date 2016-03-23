Hi there! Jadler 1.3.0 brings many goodies you don't want to miss:

### Verification Results Explanation
So, the verification failed. And now what? `1.3.0` brings a new feature, when a verification fails the exact reason is logged on the `INFO` level. Let's say you have the following verification:

```
verifyThatRequest()
    .havingMethodEqualTo("GET")
    .havingPathEqualTo("/accounts/1")
    .havingBody(isEmptyOrNullString())
.receivedTimes(1);
```

So basically you expect exactly 1 `GET` request on `/accounts/1' with an empty body. But instea