You need to define a logout endpoint using the `LogoutHandler` to handle logout.

**>> Read the [documentation](http://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

**Example:**

```java
return new LogoutHandler(vertx, sessionStore, new LogoutHandlerOptions(), config);
```

## Identity-provider logout and shared sessions

SSO logout notifications received by a client callback are handled by the configured `SessionLogoutHandler`. To share the mappings between identity-provider session keys and application sessions, configure `DefaultSessionLogoutHandler` with `VertxLocalMapStore` or `VertxClusteredMapStore` from `org.pac4j.vertx.core.store`.

See [Session stores and clustering](https://github.com/pac4j/vertx-pac4j/wiki/Session-stores-and-clustering) for configuration examples, the distinction between SSO mappings and HTTP sessions, the back-channel persistence issue, and the integration test.
