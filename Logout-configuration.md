You need to define a logout endpoint using the `LogoutHandler` to handle logout.

**>> Read the [documentation](http://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

**Example:**

```java
return new LogoutHandler(vertx, sessionStore, new LogoutHandlerOptions(), config);
```
