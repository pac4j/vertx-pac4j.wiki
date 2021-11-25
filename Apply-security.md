You can protect (authentication + authorization) the URLs of web application/services by using the `SecurityHandler`.

**>> Read the [documentation](http://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

**Example:**

```
return new SecurityHandler(vertx, sessionStore, config, provider, options);
```
