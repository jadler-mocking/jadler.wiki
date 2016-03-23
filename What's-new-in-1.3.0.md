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

So basically you expect exactly 1 `GET` request on `/accounts/1' with an empty body. But instead of that your test issued just one `DELETE` request on `/accounts/1` and one `POST` request on `/accounts` with a nonempty body.

After the verification fails you can find the reason in your test logs on an `INFO` level:

```
```