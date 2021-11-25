You need to define a callback endpoint using the `CallbackFilter` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

**Example:**

```java
final CallbackHandlerOptions callbackHandlerOptions = new CallbackHandlerOptions().setDefaultUrl("/").setMultiProfile(true);
final CallbackHandler callbackHandler = new CallbackHandler(vertx, sessionStore, config, callbackHandlerOptions);
router.get("/callback").handler(callbackHandler);
router.post("/callback").handler(BodyHandler.create().setMergeFormAttributes(true));
router.post("/callback").handler(callbackHandler);
```
