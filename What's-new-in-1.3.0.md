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

So basically you expect exactly 1 `GET` request on `/accounts/1` with an empty body. But instead of that your test issued just one `DELETE` request on `/accounts/1` and one `POST` request on `/accounts` with a nonempty body.

After the verification fails you can find the reason in your test logs on an `INFO` level:

```
[INFO] JadlerMocker.java(454) net.jadler.JadlerMocker: Verification failed, here is a list of requests received so far:
Request #1: {method=DELETE, URI=http://localhost:37709/accounts, parameters=[], headers=[host: localhost:37709, user-agent: Jakarta Commons-HttpClient/3.1], encoding=<none>, body=<empty>}
  matching predicates:
    body is (null or an empty string)
  clashing predicates:
    REQUIRED: method is equalToIgnoringCase("GET") BUT was DELETE
    REQUIRED: Path is "/accounts/1" BUT was "/accounts"
Request #2: {method=POST, URI=http://localhost:37709/accounts, parameters=[], headers=[content-length: 14, host: localhost:37709, user-agent: Jakarta Commons-HttpClient/3.1], encoding=<none>, body=<nonempty>}
  matching predicates: <none>
  clashing predicates:
    REQUIRED: method is equalToIgnoringCase("GET") BUT was POST
    REQUIRED: Path is "/accounts/1" BUT was "/accounts"
    REQUIRED: body is (null or an empty string) BUT was "{\"account\":{}}"
```